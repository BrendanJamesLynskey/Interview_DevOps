# Problem 02: SLO/SLI Design

## Problem Statement

Design SLOs for an e-commerce platform with the following user journeys: product search, product page view, add to cart, checkout, and order tracking. The platform serves 10 million daily active users and generates $50M in monthly revenue. Define SLIs, set SLO targets, configure error budgets, and design the alerting strategy.

---

## Worked Solution

### Step 1: Map User Journeys to SLIs

| Journey | SLI Type | Measurement Point |
|---|---|---|
| Product search | Availability + Latency | Load balancer (search endpoint) |
| Product page view | Availability + Latency | Load balancer (product endpoint) |
| Add to cart | Availability | Load balancer (cart endpoint) |
| Checkout | Availability + Correctness | Load balancer + synthetic monitors |
| Order tracking | Availability + Latency | Load balancer (tracking endpoint) |

### Step 2: Define SLIs Precisely

**Availability SLI**: The proportion of valid HTTP requests that return a successful response (2xx or 3xx status code, excluding client errors 4xx that are not caused by the server).

```promql
# Availability SLI
sum(rate(http_requests_total{status!~"5.."}[5m]))
/
sum(rate(http_requests_total[5m]))
```

**Latency SLI**: The proportion of valid HTTP requests that are served within a latency threshold.

```promql
# Latency SLI (requests under 500ms)
sum(rate(http_request_duration_seconds_bucket{le="0.5"}[5m]))
/
sum(rate(http_request_duration_seconds_count[5m]))
```

**Correctness SLI (checkout)**: The proportion of checkout attempts that result in a correctly processed order (payment captured, order created, confirmation sent).

### Step 3: Set SLO Targets

| Journey | SLI | SLO Target | Error Budget (30 days) |
|---|---|---|---|
| Product search | Availability | 99.9% | 43.2 minutes |
| Product search | Latency (< 500ms) | 99.0% | 432 minutes |
| Product page | Availability | 99.9% | 43.2 minutes |
| Product page | Latency (< 300ms) | 99.0% | 432 minutes |
| Add to cart | Availability | 99.95% | 21.6 minutes |
| Checkout | Availability | 99.99% | 4.3 minutes |
| Checkout | Correctness | 99.99% | 4.3 minutes |
| Order tracking | Availability | 99.9% | 43.2 minutes |

Checkout has the strictest SLO because it directly impacts revenue. A failed checkout means lost revenue. Product search has a looser latency SLO because users tolerate slightly slower search more than failed purchases.

### Step 4: Calculate Business Impact

Monthly revenue: $50M
Revenue per minute: $50M / (30 * 24 * 60) = ~$1,157/minute

| SLO Violation | Budget | Revenue at Risk |
|---|---|---|
| Checkout at 99.99% | 4.3 min/month | $5,000 |
| Checkout at 99.9% | 43 min/month | $50,000 |
| Checkout at 99.0% | 432 min/month | $500,000 |

This analysis justifies significant investment in checkout reliability.

### Step 5: Design Error Budget Alerting

```yaml
# Prometheus alert rules for checkout SLO
groups:
  - name: checkout-slo
    rules:
      # Fast burn: 14.4x over 1h AND 5m
      - alert: CheckoutSLOFastBurn
        expr: |
          (
            1 - sum(rate(http_requests_total{handler="/checkout",status!~"5.."}[1h]))
            / sum(rate(http_requests_total{handler="/checkout"}[1h]))
          ) > (14.4 * 0.0001)
          and
          (
            1 - sum(rate(http_requests_total{handler="/checkout",status!~"5.."}[5m]))
            / sum(rate(http_requests_total{handler="/checkout"}[5m]))
          ) > (14.4 * 0.0001)
        labels:
          severity: critical
          journey: checkout
        annotations:
          summary: "Checkout error budget burning fast (14.4x rate)"
          runbook: "https://wiki.example.com/runbooks/checkout-errors"

      # Slow burn: 3x over 6h AND 30m
      - alert: CheckoutSLOSlowBurn
        expr: |
          (
            1 - sum(rate(http_requests_total{handler="/checkout",status!~"5.."}[6h]))
            / sum(rate(http_requests_total{handler="/checkout"}[6h]))
          ) > (3 * 0.0001)
          and
          (
            1 - sum(rate(http_requests_total{handler="/checkout",status!~"5.."}[30m]))
            / sum(rate(http_requests_total{handler="/checkout"}[30m]))
          ) > (3 * 0.0001)
        labels:
          severity: warning
          journey: checkout
```

### Step 6: Design the SLO Dashboard

Create a Grafana dashboard with:
- **Summary panel**: Current SLO compliance for each journey (green/red)
- **Error budget panel**: Remaining budget as percentage and absolute time for each journey
- **Burn rate panel**: Current burn rate for each journey (1x = normal consumption)
- **Trend panel**: SLO compliance over the past 30 days with 7-day rolling average
- **Incident overlay**: Deployment markers and incident markers on all panels

### Step 7: Define Error Budget Policy

Document and get stakeholder sign-off on the following policy:

1. Error budget status is reviewed weekly in the engineering standup
2. When any journey's budget falls below 50%, a reliability review is triggered
3. When checkout budget falls below 25%, non-critical deployments are paused
4. When checkout budget is exhausted, all feature deployments are frozen until the budget is restored
5. Exceptions to the freeze require VP-level approval
6. Monthly SLO report is shared with executive team

### Step 8: Implement Synthetic Monitoring

In addition to real-user metrics, implement synthetic monitoring for the checkout journey:

```python
# Synthetic checkout test (runs every 60 seconds from 3 regions)
def test_checkout_flow():
    session = requests.Session()
    # Search for a test product
    search = session.get(f"{BASE_URL}/api/search?q=test-product")
    assert search.status_code == 200
    # View product page
    product = session.get(f"{BASE_URL}/api/products/test-001")
    assert product.status_code == 200
    # Add to cart
    cart = session.post(f"{BASE_URL}/api/cart", json={"sku": "test-001", "qty": 1})
    assert cart.status_code == 200
    # Checkout with test payment
    checkout = session.post(f"{BASE_URL}/api/checkout", json=TEST_PAYMENT)
    assert checkout.status_code == 200
    assert checkout.json()["status"] == "completed"
```

Synthetic monitoring catches issues that metric-based SLIs might miss, such as functional correctness problems where the API returns 200 but the checkout is not actually processed correctly.
