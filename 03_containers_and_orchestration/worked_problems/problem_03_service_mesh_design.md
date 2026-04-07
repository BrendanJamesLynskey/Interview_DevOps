# Problem 03: Service Mesh Design

## Problem Statement

Your organisation operates 40 microservices on Kubernetes. Inter-service communication is currently unencrypted, there is no consistent approach to retries or circuit breaking, and debugging cross-service issues requires manually correlating logs from multiple services. Design a service mesh implementation plan that addresses security (mTLS), reliability (retries, circuit breaking), and observability (distributed tracing).

---

## Worked Solution

### Step 1: Select the Service Mesh

Evaluate options based on the requirements:

| Criteria | Istio | Linkerd | Consul Connect |
|---|---|---|---|
| mTLS | Yes, automatic | Yes, automatic | Yes, automatic |
| Traffic management | Advanced | Basic | Moderate |
| Observability | Rich (Kiali, Jaeger) | Good (built-in dashboard) | Moderate |
| Resource overhead | Higher (~100 MB/sidecar) | Lower (~25 MB/sidecar) | Moderate |
| Complexity | High | Low | Moderate |
| Community | Large | Growing | Large |

**Decision**: Select Istio for its comprehensive feature set, given the requirement for advanced traffic management and rich observability. If resource overhead is a major concern, Linkerd is a strong alternative.

### Step 2: Plan the Rollout

Phase the rollout to manage risk. Do not enable the mesh for all 40 services simultaneously.

**Phase 1 (Weeks 1-4): Non-production**
- Install Istio on the staging cluster
- Enable sidecar injection for 5 pilot services
- Validate that existing functionality is preserved
- Measure resource overhead and latency impact

**Phase 2 (Weeks 5-8): Production pilot**
- Enable sidecar injection for the same 5 services in production
- Run in permissive mTLS mode (accept both encrypted and unencrypted traffic)
- Monitor for issues
- Validate observability data (traces, metrics)

**Phase 3 (Weeks 9-16): Production rollout**
- Enable sidecar injection for remaining services in batches of 5-10
- Maintain permissive mTLS until all services have sidecars
- Switch to strict mTLS once all services are in the mesh

**Phase 4 (Weeks 17+): Advanced features**
- Implement authorisation policies
- Configure retries and circuit breaking
- Enable canary deployments using Istio traffic management

### Step 3: Configure mTLS

```yaml
# Enable strict mTLS mesh-wide
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: STRICT

---
# Exception: allow non-mesh services to reach a specific service
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: allow-legacy
  namespace: platform
spec:
  selector:
    matchLabels:
      app: legacy-adapter
  mtls:
    mode: PERMISSIVE
```

### Step 4: Configure Reliability Patterns

```yaml
# Retry policy for product-service
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: product-service
  namespace: platform
spec:
  hosts:
    - product-service
  http:
    - route:
        - destination:
            host: product-service
      retries:
        attempts: 3
        perTryTimeout: 2s
        retryOn: 5xx,reset,connect-failure,retriable-4xx
      timeout: 10s

---
# Circuit breaker for payment-service
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: payment-service
  namespace: pci-scope
spec:
  host: payment-service
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
      http:
        h2UpgradePolicy: DEFAULT
        http1MaxPendingRequests: 50
        http2MaxRequests: 100
    outlierDetection:
      consecutive5xxErrors: 5
      interval: 30s
      baseEjectionTime: 60s
      maxEjectionPercent: 50
```

### Step 5: Configure Observability

**Distributed tracing with Jaeger:**

```yaml
# Istio telemetry configuration
apiVersion: telemetry.istio.io/v1
kind: Telemetry
metadata:
  name: mesh-default
  namespace: istio-system
spec:
  tracing:
    - providers:
        - name: jaeger
      randomSamplingPercentage: 10.0
```

Applications must propagate trace headers (B3 or W3C TraceContext) through their code for distributed traces to connect spans across services.

**Metrics with Prometheus:**

Istio sidecars automatically expose metrics for every request:
- `istio_requests_total` (request count by source, destination, response code)
- `istio_request_duration_milliseconds` (latency histogram)
- `istio_tcp_sent_bytes_total` / `istio_tcp_received_bytes_total`

**Visualization with Kiali:**

Kiali provides a service topology graph that shows traffic flow between services, request rates, error rates, and latency. This replaces manual log correlation for debugging cross-service issues.

### Step 6: Implement Authorisation Policies

```yaml
# Only allow API gateway to call product-service
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: product-service-policy
  namespace: platform
spec:
  selector:
    matchLabels:
      app: product-service
  action: ALLOW
  rules:
    - from:
        - source:
            principals:
              - "cluster.local/ns/platform/sa/api-gateway"
      to:
        - operation:
            methods: ["GET"]
            paths: ["/api/v1/products*"]
    - from:
        - source:
            principals:
              - "cluster.local/ns/platform/sa/order-service"
      to:
        - operation:
            methods: ["GET"]
            paths: ["/api/v1/products/*/inventory"]
```

### Step 7: Measure Impact

Track before and after metrics:

| Metric | Before Mesh | After Mesh | Notes |
|---|---|---|---|
| Unencrypted inter-service traffic | 100% | 0% | mTLS enforced |
| Mean time to diagnose cross-service issues | 2 hours | 15 minutes | Distributed tracing |
| Cascading failures per quarter | 5 | 1 | Circuit breaking |
| Memory overhead per pod | 0 | +25-100 MB | Sidecar cost |
| P99 latency increase | 0 | +2-5 ms | Sidecar proxy hop |

### Step 8: Operational Considerations

- **Sidecar resource allocation**: Set appropriate resource requests/limits for sidecars to avoid resource contention
- **Upgrade strategy**: Istio control plane upgrades should use canary upgrade strategy
- **Debugging**: When issues arise, determine whether the issue is in the application or the mesh by testing with and without the sidecar
- **Exception handling**: Maintain a clear process for granting mesh exceptions for services that cannot run with sidecars
