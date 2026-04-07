# Problem 01: Observability Stack Design

## Problem Statement

You are designing the observability stack for a platform running 30 microservices on Kubernetes. The platform handles 100,000 requests per second. Requirements include sub-minute alerting on SLO violations, distributed tracing for debugging latency issues, centralised logging with 30-day retention, and cost-effective long-term metrics storage. Design the complete observability architecture.

---

## Worked Solution

### Step 1: Choose the Technology Stack

| Pillar | Tool | Rationale |
|---|---|---|
| Metrics | Prometheus + Mimir | Industry standard, PromQL, Mimir for long-term storage |
| Logs | Grafana Loki | Cost-effective, label-indexed, integrates with Grafana |
| Traces | Grafana Tempo | Scales well, integrates with Grafana, supports OpenTelemetry |
| Visualisation | Grafana | Unified platform for all three pillars |
| Collection | OpenTelemetry Collector | Vendor-neutral, handles all signal types |
| Alerting | Grafana Alerting + PagerDuty | Unified alerting across metrics and logs |

### Step 2: Design the Architecture

```
Applications (instrumented with OTel SDK)
    |
    v
OpenTelemetry Collector (DaemonSet)
    |
    +-- Metrics --> Prometheus --> Mimir (long-term)
    |
    +-- Traces --> Tempo
    |
    +-- Logs --> Fluent Bit --> Loki

All --> Grafana (dashboards, alerts, exploration)
         |
         +--> PagerDuty (pages)
         +--> Slack (notifications)
```

### Step 3: Metrics Architecture

```yaml
# Prometheus deployment (per-cluster)
# Scrapes metrics from all pods, nodes, and Kubernetes components
# Retains 15 days of local data
# Writes to Mimir for long-term storage

# Mimir configuration (centralised)
# Receives metrics from all Prometheus instances
# Provides global query across clusters
# Retains 1 year of data in object storage (S3)
# Compaction reduces storage costs over time
```

Estimated metrics volume: 30 services x ~500 series each = ~15,000 active series per cluster. With labels, approximately 50,000 total series. Prometheus can handle this on a single instance.

### Step 4: Logging Architecture

```yaml
# Fluent Bit DaemonSet configuration
apiVersion: v1
kind: ConfigMap
metadata:
  name: fluent-bit-config
data:
  fluent-bit.conf: |
    [SERVICE]
        Flush         5
        Log_Level     info

    [INPUT]
        Name              tail
        Path              /var/log/containers/*.log
        Parser            cri
        Tag               kube.*
        Mem_Buf_Limit     5MB

    [FILTER]
        Name                kubernetes
        Match               kube.*
        Merge_Log           On
        Keep_Log            Off

    [OUTPUT]
        Name                loki
        Match               *
        Host                loki-gateway
        Port                80
        Labels              job=fluent-bit, namespace=$kubernetes['namespace_name'], pod=$kubernetes['pod_name']
```

Estimated log volume: 100K RPS x ~500 bytes per log = ~50 MB/s = ~4.3 TB/day. With 30-day retention: ~130 TB. Loki with S3 backend handles this efficiently because it only indexes labels.

### Step 5: Tracing Architecture

Configure OpenTelemetry Collector to receive traces and export to Tempo:

```yaml
# OTel Collector configuration
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    timeout: 5s
    send_batch_size: 1000
  tail_sampling:
    decision_wait: 10s
    policies:
      - name: errors
        type: status_code
        status_code: { status_codes: [ERROR] }
      - name: slow
        type: latency
        latency: { threshold_ms: 1000 }
      - name: random
        type: probabilistic
        probabilistic: { sampling_percentage: 10 }

exporters:
  otlp:
    endpoint: tempo:4317

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch, tail_sampling]
      exporters: [otlp]
```

Tail sampling keeps 100% of error and slow traces but only 10% of normal traces, significantly reducing storage costs.

### Step 6: Alerting Configuration

Implement SLO-based alerting for each service:
- Fast burn rate alerts (14.4x over 1h) route to PagerDuty as critical pages
- Slow burn rate alerts (1x over 3d) route to Slack as warnings
- Infrastructure alerts (node down, disk full, OOM kills) route based on severity

### Step 7: Cost Estimation

| Component | Resources | Estimated Monthly Cost |
|---|---|---|
| Prometheus | 2 replicas, 8 CPU, 32 GB RAM | $500 |
| Mimir | 3 replicas + S3 storage | $800 |
| Loki | 3 replicas + S3 storage (130 TB) | $3,000 |
| Tempo | 2 replicas + S3 storage | $400 |
| Grafana | 2 replicas | $200 |
| OTel Collectors | DaemonSet (per node) | $300 |
| Fluent Bit | DaemonSet (per node) | $150 |
| **Total** | | **~$5,350/month** |

This is significantly cheaper than equivalent SaaS solutions (Datadog at this scale would cost $20,000-50,000/month) but requires operational investment.
