# NVIDIA DCGM Exporter (optional)

Expose NVIDIA GPU utilisation, memory, temperature, power and other DCGM
metrics through a Prometheus-compatible endpoint. The chart deploys a DaemonSet
with one exporter per selected GPU node. No monitoring stack is required to run
the exporter.

## Prerequisites

- NVIDIA GPUs, compatible host drivers and a working NVIDIA container runtime
- An NVIDIA RuntimeClass named `nvidia`, unless overridden for your cluster
- GPU worker nodes labelled `node-role.kubernetes.io/gpu-worker=true` (matching
  the device plugin); adapt both components if using different node labels
- The shared `nvidia` namespace, provided by `infrastructure/base/nvidia` (already
  included in the template cluster)

The exporter needs GPU visibility, the kubelet pod-resources socket and elevated
permissions (including SYS_ADMIN for profiling metrics). The existing
`nvidia` namespace permits these workloads. Do not expose its metrics publicly.
If a GPU Operator installation already manages DCGM Exporter, do not enable a
second instance.

## Enable

1. Ensure NVIDIA GPU support is configured as described above and retain the
   shared `../base/nvidia` entry in the infrastructure Kustomization. The device
   plugin and exporter may be selected independently; do not remove the shared
   namespace while any NVIDIA workloads still need it.
2. Uncomment `# - nv-dcgm-exporter` in
   `infrastructure/template-cluster/kustomization.yaml` (or the corresponding
   cluster overlay).
3. Adjust `release-patch.yaml` for your monitoring stack. For different GPU
   node labels or taints, adjust the base or replace the corresponding values
   in your cluster overlay.
4. Reconcile the infrastructure Kustomization.

Eternium's read-only root filesystem and resource requests/limits are retained.
If your runtime needs writable paths, configure dedicated writable mounts and
review CPU and memory requirements for your GPUs.

## Scraping

The chart exposes internal metrics on port 9400 at `/metrics`. No ingress or
public endpoint is configured, and no ServiceMonitor is created by default.

- For Prometheus Operator or Alloy ServiceMonitor discovery, enable
  `serviceMonitor.enabled` once the ServiceMonitor CRD is installed and ensure
  your scraper discovers the resource in the `nvidia` namespace.
- For another monitoring stack, discover and scrape each exporter pod or service
  endpoint individually so metrics from every GPU node are collected.

Refer to the [NVIDIA DCGM Exporter documentation](https://docs.nvidia.com/datacenter/dcgm/latest/installation/install-dcgm-exporter.html)
for hardware and runtime compatibility.
