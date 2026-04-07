# Problem 03: Rollback Strategy

## Problem Statement

Your team deploys a customer-facing e-commerce platform multiple times per day. A recent deployment introduced a subtle bug in the checkout flow that was not caught by automated tests. The bug caused a 15% increase in failed transactions, and it took 45 minutes to detect and 30 minutes to rollback manually. Design a comprehensive rollback strategy that reduces detection time to under 5 minutes and rollback time to under 2 minutes.

---

## Worked Solution

### Step 1: Analyse the Current Failure Mode

The 45-minute detection delay indicates:
- Insufficient real-time monitoring of business metrics
- No automated canary analysis during deployment
- No synthetic transaction monitoring

The 30-minute manual rollback indicates:
- Rollback requires manual intervention and coordination
- No pre-planned rollback procedure
- Possibly requires a new build/deploy cycle

### Step 2: Design the Detection Layer

Implement multi-signal detection that catches issues within 5 minutes:

**Application metrics (Prometheus)**:
```yaml
# Alert rules for the checkout service
groups:
  - name: checkout-alerts
    rules:
      - alert: CheckoutErrorRateHigh
        expr: |
          sum(rate(checkout_transactions_total{status="failed"}[2m]))
          /
          sum(rate(checkout_transactions_total[2m]))
          > 0.05
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Checkout failure rate above 5%"

      - alert: CheckoutLatencyHigh
        expr: |
          histogram_quantile(0.99, rate(checkout_duration_seconds_bucket[2m]))
          > 2.0
        for: 2m
        labels:
          severity: warning
```

**Synthetic monitoring**: Run synthetic checkout transactions every 60 seconds from multiple regions. These transactions use test accounts and test payment methods to exercise the full checkout flow.

```python
# Synthetic checkout monitor
def synthetic_checkout():
    session = requests.Session()
    # Add item to cart
    response = session.post(f"{BASE_URL}/api/cart/add", json={"sku": "TEST-001", "qty": 1})
    assert response.status_code == 200
    # Initiate checkout
    response = session.post(f"{BASE_URL}/api/checkout", json=TEST_PAYMENT)
    assert response.status_code == 200
    assert response.json()["status"] == "completed"
    # Record success metric
    synthetic_checkout_success.inc()
```

**Business metric monitoring**: Track conversion rate, average order value, and cart abandonment rate in real-time. Compare current values against historical baselines (same hour, same day of week).

**Deployment correlation**: Annotate monitoring dashboards with deployment events so that metric changes are immediately visible in the context of recent deployments.

### Step 3: Design the Canary Deployment Strategy

Prevent bad deployments from reaching 100% of traffic:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: checkout-service
spec:
  strategy:
    canary:
      steps:
        # Phase 1: 5% traffic for 3 minutes
        - setWeight: 5
        - pause: { duration: 3m }
        - analysis:
            templates:
              - templateName: checkout-health
            args:
              - name: service-name
                value: checkout-service-canary
        # Phase 2: 25% traffic for 5 minutes
        - setWeight: 25
        - pause: { duration: 5m }
        - analysis:
            templates:
              - templateName: checkout-health
        # Phase 3: 50% traffic for 5 minutes
        - setWeight: 50
        - pause: { duration: 5m }
        - analysis:
            templates:
              - templateName: checkout-health
        # Phase 4: Full rollout
        - setWeight: 100
---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: checkout-health
spec:
  metrics:
    - name: error-rate
      interval: 30s
      count: 6
      successCondition: result[0] < 0.02
      failureLimit: 2
      provider:
        prometheus:
          address: http://prometheus:9090
          query: |
            sum(rate(checkout_transactions_total{service="{{args.service-name}}",status="failed"}[2m]))
            /
            sum(rate(checkout_transactions_total{service="{{args.service-name}}"}[2m]))
    - name: latency-p99
      interval: 30s
      count: 6
      successCondition: result[0] < 2.0
      failureLimit: 2
      provider:
        prometheus:
          address: http://prometheus:9090
          query: |
            histogram_quantile(0.99, rate(checkout_duration_seconds_bucket{service="{{args.service-name}}"}[2m]))
```

### Step 4: Design the Automated Rollback Mechanism

When canary analysis fails or alerts fire:

1. **Automatic canary rollback** (under 30 seconds): Argo Rollouts detects the failed analysis and sets canary weight to 0, routing all traffic back to the stable version.

2. **Manual emergency rollback** (under 2 minutes): For issues detected after full rollout:

```bash
# Option 1: Argo Rollouts undo
kubectl argo rollouts undo checkout-service

# Option 2: ArgoCD rollback to previous sync
argocd app history checkout-service
argocd app rollback checkout-service <revision>

# Option 3: Git revert (triggers GitOps sync)
git revert HEAD
git push origin main
```

3. **Feature flag kill switch** (under 10 seconds): For features deployed behind flags, disable the flag immediately through the feature flag management UI or API.

```bash
# LaunchDarkly API to disable a feature flag
curl -X PATCH https://app.launchdarkly.com/api/v2/flags/production/new-checkout-flow \
  -H "Authorization: api-key" \
  -d '[{"op": "replace", "path": "/environments/production/on", "value": false}]'
```

### Step 5: Design the Rollback Decision Matrix

| Signal | Action | Automation Level |
|---|---|---|
| Canary error rate > 2% | Abort canary, rollback | Fully automated |
| Canary latency p99 > 2s | Abort canary, rollback | Fully automated |
| Synthetic monitor fails 3 times | Page on-call, auto-rollback | Automated with notification |
| Business metric drops > 10% | Page on-call, manual decision | Semi-automated |
| Customer reports | Investigate, manual rollback | Manual |

### Step 6: Post-Rollback Procedure

After any rollback:

1. Confirm service is restored by checking metrics and synthetic monitors
2. Notify stakeholders through automated incident notification
3. Create an incident ticket automatically
4. Preserve the failed canary's logs and metrics for investigation
5. Conduct a blameless post-mortem within 48 hours
6. Add a test case that would have caught the issue to prevent recurrence

### Step 7: Testing the Rollback Strategy

Regularly validate rollback works:

- Monthly rollback drills during business hours
- Chaos engineering: intentionally deploy a known-bad version to staging and verify automated rollback triggers
- Measure rollback duration in each drill and track improvement over time
- Document rollback procedures and keep them updated

### Step 8: Expected Outcomes

| Metric | Before | After |
|---|---|---|
| Detection time | 45 minutes | Under 5 minutes (canary) |
| Rollback time | 30 minutes | Under 2 minutes |
| Blast radius | 100% of users | 5% of users (canary phase) |
| Manual steps | 8+ steps | 0 (automated) or 1 (click rollback) |
| User impact duration | 75 minutes | Under 7 minutes |
