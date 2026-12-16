# Optional Valkey Cluster

The Blueprint ships with the standalone, replicated Valkey chart enabled by
default. This optional component adds an operator-managed Valkey Cluster for
sharded workloads. It is a separate deployment, **not** an in-place upgrade or
data migration from the existing Valkey release.

## Topology and dependencies

- Valkey Operator chart 0.10.1, watching only the `valkey-cluster` namespace with namespace-scoped manager RBAC
- Valkey 9.2.2, three shards with one primary and one replica per shard (six nodes)
- Six persistent claims of 5Gi each (30Gi total requested), with Retain reclaim policy
- Preferred per-shard node spreading; choose enough worker nodes and suitable storage to tolerate your expected failures
- Separate `valkey-operator` and `valkey-cluster` namespaces, owned by the infrastructure tier; no resource or credential collision with the existing `valkey` namespace
- No Prometheus Operator, Grafana or Alloy dependency; Valkey metrics exporter sidecar is enabled and monitor CRs are optional

The infrastructure tier creates both namespaces and installs the operator and its
CRDs. The existing databases Flux Kustomization depends on infrastructure, so
the cluster is only applied after infrastructure is ready.

## Enable the cluster

1. Update the storage class in `valkey-cluster-patch.yaml` (the example uses
   `nfs-client`) and review the topology and resource requirements in
   `databases/base/valkey-cluster/valkeycluster.yaml`.
2. Configure your own age recipient in the repository's `.sops.yaml` and ensure
   the private key is available to Flux, as described in the root README.
3. Generate separate admin and application passwords. From the repository root:

```bash
(
  set -euo pipefail
  umask 077
  secret_file=databases/template-cluster/valkey-cluster/valkey-cluster-users.sops.yaml
  test ! -e "$secret_file"
  tmp_dir="$(mktemp -d)"
  trap 'rm -rf "$tmp_dir"' EXIT

  openssl rand -hex 32 | tr -d '\n' > "$tmp_dir/default"
  openssl rand -hex 32 | tr -d '\n' > "$tmp_dir/app"

  kubectl create secret generic valkey-cluster-users \
    --namespace valkey-cluster \
    --from-file=valkey-password="$tmp_dir/default" \
    --from-file=app-password="$tmp_dir/app" \
    --dry-run=client -o yaml |
    sops encrypt --filename-override "$secret_file" > "$tmp_dir/secret.sops.yaml"

  mv "$tmp_dir/secret.sops.yaml" "$secret_file"
)
just list-sops
```

   Check that the new file is reported as `[ENC]` before committing it (or use
   `sops filestatus` if you do not use `just`). The command refuses to overwrite
   an existing Secret manifest and writes only encrypted YAML into the repository.
   If you have renamed the template-cluster directories, use the corresponding
   path instead.

4. Uncomment `valkey-cluster-users.sops.yaml` in this directory's
   `kustomization.yaml`. The public Blueprint intentionally contains no
   credentials or encrypted Secret tied to someone else's age key.
5. Uncomment `valkey-operator` in
   `infrastructure/template-cluster/kustomization.yaml` and
   `valkey-cluster` in `databases/template-cluster/kustomization.yaml`.
   Leave the existing `valkey` entry enabled if you want both deployments.

From the repository root, validate the builds before committing:

```bash
kustomize build infrastructure/template-cluster
kustomize build databases/template-cluster
```

Once Flux has reconciled:

```bash
kubectl -n valkey-operator get helmrelease valkey-operator
kubectl -n valkey-cluster get valkeyclusters,valkeynodes,pods,pvc,svc
kubectl -n valkey-cluster describe valkeycluster cluster
```

Check the cluster Ready condition, all six instances, and that the PVCs are
bound. Test reading and writing through a cluster-aware client before using it
for real workloads.

## Authentication and client compatibility

The default user is password-protected and intended for administration. The
example `app` user has a separate password, restricted command permissions
and access to keys prefixed with `app:`. Review its ACL for your application's
requirements, including scripts, pub/sub and cross-slot commands; do not use
the administrator account for routine application access.

Use a cluster-aware Valkey/Redis client. Follow the topology advertised by the
cluster rather than treating it as a standalone endpoint. This configuration
does not opt into Valkey 9's multiple logical databases in cluster mode; use
database 0 unless your chosen client and deployment are explicitly configured
and tested for multiple databases.

The example is intended for private in-cluster traffic. It does not configure
TLS or public ingress. Restrict access using network policies appropriate to
your CNI and client namespaces; configure TLS when your threat model requires
encrypted transport. Do not expose the Valkey node or cluster bus ports publicly.

The PVCs preserve storage across pod replacements, but are not a backup or a
guarantee against data loss. The operator's Retain policy is separate from the
underlying storage class's PV reclaim policy. Review snapshot/AOF settings, failover behaviour
and backup/recovery requirements for your workload before storing important
data.

## Optional monitoring

No monitoring CRDs are referenced by the default build. The node exporter
exposes Prometheus metrics on port 9121. If you already have the Prometheus
Operator CRDs and a compatible scraper:

- Set `metrics.serviceMonitor.enabled: true` in the
  `infrastructure/template-cluster/valkey-operator/valkey-operator-patch.yaml` overlay
- Uncomment `podmonitor.yaml` in this directory's `kustomization.yaml`
- Configure your scraper to discover the monitor resources

## Removal

Do not remove an active cluster's infrastructure and database overlays
simultaneously. First back up or migrate any data, remove the database
overlay and let deletion finish while the operator remains available. Then
remove the operator overlay if no cluster uses it. Flux pruning removes the
managed namespaces when their owning infrastructure overlay is removed;
namespace deletion can also delete PVCs, so independently protect any data
that must survive.

## References

- [Valkey Operator chart](https://github.com/valkey-io/valkey-helm/tree/valkey-operator-0.10.1/valkey-operator)
- [ValkeyCluster configuration](https://github.com/valkey-io/valkey-operator/blob/v0.10.0/docs/valkeycluster.md)
