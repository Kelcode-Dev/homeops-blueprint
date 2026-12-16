# ClamAV (optional)

Provides a shared, in-cluster malware scanning service using the official
ClamAV Debian image. Client applications must explicitly submit files for
scanning; enabling the service does not automatically scan other workloads.

## Prerequisites

- A StorageClass that can provision a 5Gi ReadWriteOnce volume writable by
  UID/GID 1000 (check ownership and root-squash behaviour with NFS).
- At least 4Gi of memory available for the scanner's request; its limit is
  6Gi. Review scheduling and resource sizing for your workload.
- Outbound DNS and HTTPS connectivity to update the signature database.
- A CNI that enforces Kubernetes NetworkPolicy.

## Enable

1. Set the appropriate StorageClass in `pvc-patch.yaml`.
2. Uncomment `# - clamav` in
   `infrastructure/template-cluster/kustomization.yaml` (or the corresponding
   cluster overlay).
3. Reconcile the infrastructure Kustomization. Initial signature downloads can
   take time; the startup probe allows up to 30 minutes.

The base runs as an unprivileged user with a read-only root filesystem. Logs
and temporary files use bounded emptyDir volumes. The signature database is
persisted in the PVC and updated by freshclam.

## Client access

The service is internal-only at `clamav.clamav.svc:3310`. The clamd TCP
protocol has no built-in authentication or transport encryption. Do not
expose it publicly or through an ingress or tunnel.

The included NetworkPolicy allows TCP 3310 only from matching client pods in
matching namespaces (both selectors must match):

- Client namespace label: `security.kelcode.co.uk/clamav-access: "true"`
- Client workload pod-template label:
  `security.kelcode.co.uk/clamav-client: "true"`

Manage these labels declaratively on the client namespace and workload
manifests. No clients are authorised by default. This policy requires an
enforcing CNI; other policies must not grant broader ingress. Restrict who can
modify the authorisation labels and do not send confidential data over
untrusted network paths.

Use a ClamAV client that streams file contents to the daemon rather than
assuming that application file paths are visible inside the scanner pod.
Applications that rely on malware checks should fail closed when the daemon
is unavailable or returns errors.

## Operational notes

- Keep one replica with this single ReadWriteOnce signature database PVC. The
  Recreate strategy avoids overlapping old and new pods sharing the database.
  ReadWriteOnce does not guarantee exclusive access by a single pod.
- For multiple replicas, design separate writable signature stores per replica
  rather than scaling this Deployment against the same PVC.
- Monitor signature freshness and freshclam failures; a successful clamd PING
  checks availability, not signature age.
- Recreate updates cause a scanner outage. Validate connectivity from
  an authorised and an unauthorised client, then test with a benign antivirus
  test file before relying on the service.

See the [ClamAV documentation](https://docs.clamav.net/manual/Usage/Scanning.html)
for protocol and scanning guidance.
