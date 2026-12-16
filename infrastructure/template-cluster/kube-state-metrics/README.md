# kube-state-metrics (optional)

Exports Kubernetes object-state metrics independently of the monitoring stack.
It complements Metrics Server; it does not replace Metrics Server or collect
container CPU and memory usage.

## Enable

1. Uncomment `# - kube-state-metrics` in
   `infrastructure/template-cluster/kustomization.yaml` (or the corresponding
   cluster overlay).
2. Adjust `release-patch.yaml` if you need cluster-specific node placement
   or scrape configuration.
3. Reconcile the infrastructure Kustomization.

The base includes its own Prometheus Community HelmRepository. If the source
already exists in your cluster's GitOps configuration, reuse that source rather
than declaring it twice.

## Scraping

No Prometheus Operator CRDs or specific monitoring stack are required by default.
The chart provides an internal ClusterIP service with object metrics on port
8080 and its own telemetry on port 8081.

- For Prometheus Operator or Alloy ServiceMonitor discovery, set
  `prometheus.monitor.enabled: true` only after the ServiceMonitor CRD exists
  and configure the scraper to discover the resource.
- For annotation-based discovery, enable `prometheusScrape` if supported by
  your scraper; configure the appropriate port selection.
- For direct scraping, configure your monitoring system to scrape the service
  endpoints.

Use one discovery method per endpoint to avoid duplicate ingestion.
No ingress or public endpoint is configured. Adjust resource requests and
limits for the size of your cluster.
