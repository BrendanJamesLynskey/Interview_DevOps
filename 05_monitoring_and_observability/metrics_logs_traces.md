# Metrics, Logs, and Traces

## Overview

The three pillars of observability -- metrics, logs, and traces -- provide complementary views of system behaviour. Understanding how to instrument, collect, and analyse each pillar is essential for DevOps interviews.

---

### Q1. What are the three pillars of observability and how do they relate?

**Answer:**

The three pillars of observability are metrics, logs, and traces. Each provides a different perspective on system behaviour, and together they enable comprehensive understanding of distributed systems.

**Metrics** are numerical measurements collected at regular intervals. They answer "what is happening?" at an aggregate level. Examples include request rate (requests per second), error rate (percentage of failed requests), latency (p50, p95, p99 response times), and resource utilisation (CPU, memory, disk). Metrics are efficient to store and query because they are pre-aggregated numerical values. They are ideal for dashboards, alerting, and trend analysis.

**Logs** are timestamped records of discrete events. They answer "what happened?" at a specific moment. Examples include application error messages, HTTP access logs, system events, and audit records. Logs provide rich context for debugging but are expensive to store and query at scale because they are unstructured or semi-structured text.

**Traces** record the path of a request through a distributed system. They answer "where did time go?" by showing how a request traverses multiple services, including the duration of each hop and any errors encountered. Traces are essential for debugging latency issues and understanding dependencies in microservices architectures.

These pillars are complementary. A metric alert tells you that error rate increased. Logs tell you what errors are occurring. Traces tell you which services are involved and where the errors originate. Modern observability platforms (Datadog, Grafana Cloud, Honeycomb) integrate all three pillars, allowing you to navigate from a metric anomaly to related logs and traces in a single workflow.

---

### Q2. How does Prometheus work and what are its key concepts?

**Answer:**

Prometheus is an open-source monitoring system that collects metrics from instrumented targets by scraping HTTP endpoints. It is the de facto standard for metrics in Kubernetes environments and is a CNCF graduated project.

**Data model**: Prometheus stores time series identified by a metric name and a set of key-value labels. For example, `http_requests_total{method="GET", status="200", handler="/api/users"}` is a time series tracking GET requests to /api/users that returned 200.

**Metric types**: Counter (monotonically increasing, e.g., total requests), Gauge (can go up or down, e.g., current memory usage), Histogram (samples observations and counts them in configurable buckets, e.g., request latency distribution), and Summary (similar to histogram but calculates quantiles client-side).

**Pull model**: Prometheus scrapes targets at configured intervals rather than targets pushing metrics. This simplifies target configuration and allows Prometheus to detect target health. Service discovery integrates with Kubernetes, Consul, and cloud providers to find targets automatically.

```yaml
# Prometheus scrape configuration
scrape_configs:
  - job_name: kubernetes-pods
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: true
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_port]
        action: replace
        target_label: __address__
        regex: (.+)
        replacement: $1
```

**PromQL** is Prometheus's query language for selecting and aggregating time series:

```promql
# Error rate over the last 5 minutes
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))

# 95th percentile latency
histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))
```

**Storage**: Prometheus stores data locally on disk in a custom time-series database format. For long-term storage, Prometheus integrates with Thanos, Cortex, or Mimir, which provide distributed storage and global query capabilities across multiple Prometheus instances.

---

### Q3. How do you implement structured logging?

**Answer:**

Structured logging outputs log entries as machine-parseable data structures (typically JSON) rather than free-form text. This enables efficient searching, filtering, aggregation, and analysis of log data at scale.

**Unstructured log** (difficult to parse):
```
2024-03-15 10:23:45 ERROR Failed to process order 12345 for user john@example.com: payment declined
```

**Structured log** (machine-parseable):
```json
{
  "timestamp": "2024-03-15T10:23:45.123Z",
  "level": "error",
  "message": "Failed to process order",
  "service": "order-service",
  "order_id": "12345",
  "user_email": "john@example.com",
  "error": "payment_declined",
  "trace_id": "abc123def456",
  "span_id": "789xyz"
}
```

**Benefits of structured logging**: Fields can be indexed for fast search (find all errors for order_id 12345). Aggregations are straightforward (count errors by error type). Correlation is possible through trace_id and span_id fields. Automated processing (alerting on specific error types) is reliable.

**Implementation** varies by language:

```python
# Python with structlog
import structlog

logger = structlog.get_logger()
logger.error("Failed to process order",
    order_id="12345",
    user_email="john@example.com",
    error="payment_declined")
```

**Log collection** in Kubernetes typically uses one of two patterns. The **sidecar pattern** deploys a log collector (Fluentbit, Vector) as a sidecar container that reads log files from a shared volume. The **DaemonSet pattern** deploys a log collector on each node that reads container logs from the node's filesystem. The DaemonSet pattern is more resource-efficient and is the standard approach.

**Log aggregation** platforms include Elasticsearch (with Kibana for visualisation), Loki (Grafana's lightweight log aggregation), and cloud-native services like CloudWatch Logs and Google Cloud Logging. Loki is increasingly popular because it indexes only labels (not full text), making it significantly cheaper to operate than Elasticsearch for many use cases.

---

### Q4. What is distributed tracing and how does OpenTelemetry work?

**Answer:**

Distributed tracing tracks the path of a request as it flows through multiple services in a distributed system. Each service creates a span (a named, timed operation), and spans are linked together into a trace using a shared trace ID.

**OpenTelemetry (OTel)** is the CNCF standard for telemetry data collection. It provides APIs, SDKs, and tools for generating, collecting, and exporting metrics, logs, and traces. OTel is vendor-neutral, meaning instrumented applications can export to any compatible backend.

**Key concepts**: A **trace** represents the entire journey of a request. A **span** represents a single operation within that trace. Spans have a start time, duration, status, and optional attributes and events. **Context propagation** passes trace context (trace ID, span ID) between services through HTTP headers (W3C Trace Context or B3 format).

```python
# OpenTelemetry instrumentation example (Python)
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

# Configure the tracer
provider = TracerProvider()
provider.add_span_processor(BatchSpanProcessor(OTLPSpanExporter()))
trace.set_tracer_provider(provider)

tracer = trace.get_tracer("order-service")

@tracer.start_as_current_span("process_order")
def process_order(order_id):
    with tracer.start_as_current_span("validate_payment") as span:
        span.set_attribute("order.id", order_id)
        result = payment_service.validate(order_id)
        if not result.success:
            span.set_status(StatusCode.ERROR, "Payment failed")
        return result
```

**Auto-instrumentation**: OTel provides automatic instrumentation libraries that add tracing to common frameworks (Flask, Django, Express, Spring) and clients (HTTP, database, message queue) without code changes. This provides immediate visibility with minimal effort.

**Backends** for trace storage and visualisation include Jaeger (open source, CNCF), Tempo (Grafana), Zipkin (open source), and commercial platforms (Datadog, Honeycomb, New Relic).

**The OpenTelemetry Collector** is a vendor-agnostic proxy that receives, processes, and exports telemetry data. It can run as a sidecar or DaemonSet and supports multiple input formats and output destinations, allowing you to switch backends without re-instrumenting applications.

---

### Q5. What is the RED method for monitoring?

**Answer:**

The RED method, popularised by Tom Wilkie, defines three key metrics for monitoring request-driven services: Rate, Errors, and Duration.

**Rate** is the number of requests per second the service is handling. This metric indicates the current load on the service and is essential for capacity planning and scaling decisions. A sudden change in rate might indicate a traffic spike, a dependency failure (if rate drops), or a bot attack.

**Errors** is the number of failed requests per second. This is typically measured as both an absolute count and a rate (error percentage). Errors should be broken down by type (HTTP 4xx vs 5xx, timeout vs connection refused) to aid diagnosis.

**Duration** is the distribution of request latency. Rather than just tracking average latency (which hides outliers), track percentiles: p50 (median), p95, and p99. A service might have a healthy p50 of 50ms but a problematic p99 of 5 seconds, indicating that some requests are hitting a slow path.

```promql
# RED metrics in PromQL
# Rate
sum(rate(http_requests_total[5m]))

# Errors
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))

# Duration (p99)
histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))
```

The RED method complements the **USE method** (Utilisation, Saturation, Errors) by Brendan Gregg, which is designed for monitoring infrastructure resources (CPU, memory, disk, network). USE monitors the resources; RED monitors the services running on those resources. Together, they provide a comprehensive monitoring strategy.

---

### Q6. How do you design a logging architecture for a Kubernetes cluster?

**Answer:**

A Kubernetes logging architecture must collect logs from all containers, enrich them with Kubernetes metadata, and deliver them to a centralised platform for search and analysis.

**Collection layer**: Deploy a log collector as a DaemonSet on each node. The collector reads container logs from the node filesystem (`/var/log/containers/`). Fluentbit is the most popular choice for Kubernetes because of its low resource footprint.

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluent-bit
  namespace: logging
spec:
  template:
    spec:
      containers:
        - name: fluent-bit
          image: fluent/fluent-bit:3.0
          volumeMounts:
            - name: varlog
              mountPath: /var/log
              readOnly: true
      volumes:
        - name: varlog
          hostPath:
            path: /var/log
```

**Enrichment**: Add Kubernetes metadata (pod name, namespace, labels, node) to each log entry. Fluentbit's kubernetes filter performs this enrichment automatically.

**Processing**: Parse structured logs (JSON), extract fields, filter noise (health check logs, debug logs in production), and transform formats as needed.

**Storage and querying**: Choose based on requirements:

| Platform | Strengths | Cost Model |
|---|---|---|
| Elasticsearch/Kibana | Full-text search, mature | Storage-based (expensive at scale) |
| Grafana Loki | Label-indexed, Grafana integration | Cheaper (no full-text index) |
| CloudWatch Logs | AWS-native, no infrastructure | Ingestion + storage |
| Google Cloud Logging | GCP-native | Ingestion + storage |

**Retention**: Define retention policies based on log type. Application logs might be retained for 30 days, audit logs for 1 year, and debug logs for 7 days. Tiered storage (hot storage for recent logs, cold storage for archives) reduces costs.

**Access control**: Restrict log access by namespace or team. Sensitive logs (audit logs, PCI-scoped logs) should have stricter access controls.

---

### Q7. How do you correlate metrics, logs, and traces?

**Answer:**

Correlating observability signals across the three pillars is essential for efficient debugging. When a metric alert fires, you need to quickly find the relevant logs and traces to diagnose the issue.

**Trace ID propagation** is the key mechanism. When a request enters the system, it is assigned a trace ID that is propagated through all services. This trace ID is included in metrics labels (where cardinality permits), log entries, and trace spans. Given a trace ID, you can find all logs and metrics associated with a specific request.

**Exemplars** in Prometheus link metrics to specific trace IDs. When Prometheus records a metric observation, it can attach an exemplar containing a trace ID. Grafana can display exemplars on metric graphs, allowing you to click from a metric data point to the corresponding trace.

```python
# Record a metric with an exemplar
from prometheus_client import Histogram

request_duration = Histogram('http_request_duration_seconds', 'Request duration')

# The exemplar links this metric observation to a trace
request_duration.observe(0.5, exemplar={'trace_id': 'abc123'})
```

**Grafana** provides integrated correlation across Loki (logs), Prometheus/Mimir (metrics), and Tempo (traces). A Grafana dashboard can display a metric panel. Clicking a data point navigates to Tempo traces for that time period. From a trace, you can navigate to Loki logs for the related service and time range.

**Log-to-trace links**: Include trace_id and span_id in every structured log entry. Logging platforms can parse these fields and provide direct links to the trace visualisation.

**Service-level correlation**: Label all telemetry (metrics, logs, traces) with consistent service identifiers (service name, namespace, environment). This enables filtering all observability data for a specific service regardless of the pillar.

The key to effective correlation is consistent labelling and the pervasive use of trace context. When every log entry, metric, and trace span includes the same identifiers, navigating between them becomes straightforward.

---

### Q8. What are the key metrics for monitoring Kubernetes clusters?

**Answer:**

Kubernetes cluster monitoring covers multiple layers: the control plane, nodes, and workloads. Each layer has distinct metrics that indicate health and performance.

**Control plane metrics:**
- API server request latency and error rate
- etcd leader changes and disk sync duration
- Scheduler queue depth and scheduling latency
- Controller manager work queue depth

**Node metrics:**
- CPU utilisation and saturation (load average)
- Memory utilisation and available memory
- Disk I/O and available space
- Network throughput and errors
- Kubelet health and pod startup latency

**Workload metrics:**
- Pod restart count (high restarts indicate crashes)
- Pod pending duration (indicates scheduling issues)
- Container CPU throttling (indicates CPU limits are too low)
- Container OOM kills (indicates memory limits are too low)
- HPA scaling events and current vs desired replicas

**Resource allocation metrics:**
- Requested vs actual CPU and memory usage (for right-sizing)
- Node allocatable vs allocated resources (for capacity planning)
- Resource quota usage per namespace

```promql
# Key PromQL queries for Kubernetes monitoring

# Pods in CrashLoopBackOff
kube_pod_container_status_waiting_reason{reason="CrashLoopBackOff"} > 0

# CPU throttling percentage
sum(rate(container_cpu_cfs_throttled_seconds_total[5m])) by (pod)
/
sum(rate(container_cpu_usage_seconds_total[5m])) by (pod)

# Memory usage vs limit
container_memory_working_set_bytes / container_spec_memory_limit_bytes

# Node disk pressure
kube_node_status_condition{condition="DiskPressure", status="true"}
```

**Monitoring stack**: The standard Kubernetes monitoring stack includes kube-state-metrics (exports Kubernetes object metrics), node-exporter (exports node-level metrics), Prometheus (collection and storage), and Grafana (visualisation). The kube-prometheus-stack Helm chart deploys all of these components together with pre-configured dashboards and alert rules.

---

### Q9. How do you implement effective alerting?

**Answer:**

Effective alerting notifies the right people about the right problems at the right time. Poor alerting leads to alert fatigue (too many alerts, causing people to ignore them) or missed incidents (too few alerts, allowing problems to go undetected).

**Alert on symptoms, not causes.** Alert on user-facing symptoms like error rate increase, latency degradation, and availability drop. Do not alert on internal metrics like CPU usage or queue depth unless they directly correlate with user impact. High CPU might be perfectly normal during peak traffic.

**Use severity levels** to route alerts appropriately:

| Severity | Criteria | Response |
|---|---|---|
| Critical | User-facing service is down or severely degraded | Page on-call immediately |
| Warning | Service is degraded but functional, or approaching limits | Notify team channel |
| Info | Unusual but not impactful, or informational | Dashboard/log only |

**Define alert thresholds based on SLOs.** If the SLO is 99.9% availability, alert when the error rate threatens to consume the error budget. Multi-window, multi-burn-rate alerts (from the SRE book) provide sensitive detection of sustained problems without alerting on brief spikes.

```yaml
# Prometheus alert rules
groups:
  - name: slo-alerts
    rules:
      # Fast burn: 14.4x burn rate over 1 hour (exhausts monthly budget in 2 days)
      - alert: HighErrorBurnRate
        expr: |
          (
            sum(rate(http_requests_total{status=~"5.."}[1h]))
            /
            sum(rate(http_requests_total[1h]))
          ) > (14.4 * 0.001)
        for: 2m
        labels:
          severity: critical

      # Slow burn: 1x burn rate over 3 days
      - alert: SlowErrorBurnRate
        expr: |
          (
            sum(rate(http_requests_total{status=~"5.."}[3d]))
            /
            sum(rate(http_requests_total[3d]))
          ) > (1 * 0.001)
        for: 1h
        labels:
          severity: warning
```

**Reduce noise** through alert deduplication (group related alerts), inhibition (suppress lower-severity alerts when a higher-severity alert is firing for the same issue), and silencing (temporarily mute alerts during planned maintenance).

**Every alert should have a runbook** that describes what the alert means, how to diagnose the issue, and what remediation steps to take. Include links to relevant dashboards, logs, and documentation directly in the alert notification.

---

### Q10. What is the ELK stack and how does it compare to modern alternatives?

**Answer:**

The ELK stack consists of Elasticsearch (search and analytics engine), Logstash (data processing pipeline), and Kibana (visualisation). Often extended to the Elastic Stack with the addition of Beats (lightweight data shippers), it has been the dominant log management solution for many years.

**Elasticsearch** stores and indexes log data, providing full-text search, structured queries, and aggregations. Its inverted index architecture enables fast search across large volumes of data. However, it requires significant resources (CPU, memory, disk) and operational expertise to run at scale.

**Logstash** processes log data through input, filter, and output plugins. It can parse unstructured logs, enrich data with additional context, and route logs to multiple destinations. Logstash is powerful but resource-heavy; Fluentd and Fluentbit are lighter alternatives.

**Kibana** provides dashboards, visualisations, and a query interface for exploring data in Elasticsearch. It supports ad-hoc queries, saved searches, and alerting.

**Modern alternatives:**

| Stack | Strengths | Trade-offs |
|---|---|---|
| ELK/Elastic | Full-text search, mature, feature-rich | Resource-intensive, expensive at scale |
| Grafana + Loki | Lightweight, label-indexed, Grafana integration | No full-text index, grep-based search |
| Grafana + Tempo | Trace storage, exemplar support | Focused on traces, not logs |
| Datadog | SaaS, integrated APM + logs + metrics | Vendor lock-in, cost |
| ClickHouse | Columnar storage, fast analytics | Less mature for logs |

**Loki** has gained significant adoption as an alternative to Elasticsearch for logs. Loki indexes only metadata labels (like Prometheus) rather than the full log content. This dramatically reduces storage and operational costs. The trade-off is that full-text search requires scanning (like grep) rather than index lookup, which is slower for large time ranges but acceptable for most debugging workflows.

For new deployments, the Grafana stack (Prometheus for metrics, Loki for logs, Tempo for traces, Grafana for visualisation) provides an integrated, cost-effective observability platform. Existing Elasticsearch deployments may continue to be the right choice if full-text search is a critical requirement.
