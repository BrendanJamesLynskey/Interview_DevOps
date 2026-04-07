# Problem 03: Incident Response Runbook

## Problem Statement

Your team operates a critical payment processing service. Create a comprehensive incident response runbook for the scenario: "Payment service error rate exceeds 5%." The runbook should guide an on-call engineer through detection, diagnosis, mitigation, and resolution.

---

## Worked Solution

### Runbook: Payment Service High Error Rate

**Alert Name**: PaymentServiceHighErrorRate
**Severity**: Critical (pages on-call)
**SLO Impact**: Directly impacts checkout availability SLO (99.99%)
**Business Impact**: Each minute of payment failures results in approximately $1,200 in lost revenue

---

### Step 1: Acknowledge and Assess

1. Acknowledge the page in PagerDuty within 5 minutes
2. Join the `#incident-payments` Slack channel
3. Check the payment service dashboard: [link to Grafana dashboard]
4. Assess severity using the following matrix:

| Error Rate | User Impact | Severity |
|---|---|---|
| 5-10% | Some payments failing | SEV2 |
| 10-50% | Significant payment failures | SEV1 |
| > 50% | Most payments failing | SEV1 (Critical) |

5. If SEV1, declare an incident using `/incident declare` in Slack

### Step 2: Gather Initial Data

Open the following dashboards and note current values:

- **Error rate**: [Grafana link] -- Current: ___%, Baseline: < 1%
- **Latency (p99)**: [Grafana link] -- Current: ___ms, Baseline: < 500ms
- **Request rate**: [Grafana link] -- Current: ___RPS, Baseline: ~500 RPS
- **Upstream dependencies**: Check status of payment processor (Stripe/Adyen)
  - Stripe status: https://status.stripe.com
  - Adyen status: https://status.adyen.com
- **Recent deployments**: [ArgoCD link] -- Last deploy: ___ minutes ago

### Step 3: Diagnose the Root Cause

Follow this decision tree:

**Was there a recent deployment (within the last 60 minutes)?**
- YES: Go to Step 4A (Deployment Rollback)
- NO: Continue

**Are upstream payment processor APIs returning errors?**
```bash
# Check payment processor connectivity
kubectl exec -n payments deploy/payment-service -- \
  curl -s -o /dev/null -w "%{http_code}" https://api.stripe.com/v1/charges -H "Authorization: Bearer $STRIPE_KEY"
```
- YES (5xx or timeout): Go to Step 4B (Upstream Failure)
- NO: Continue

**Is the database healthy?**
```bash
# Check database connectivity and performance
kubectl exec -n payments deploy/payment-service -- \
  psql $DATABASE_URL -c "SELECT 1"

# Check active connections
kubectl exec -n payments deploy/payment-service -- \
  psql $DATABASE_URL -c "SELECT count(*) FROM pg_stat_activity"

# Check for long-running queries
kubectl exec -n payments deploy/payment-service -- \
  psql $DATABASE_URL -c "SELECT pid, now() - pg_stat_activity.query_start AS duration, query FROM pg_stat_activity WHERE state = 'active' AND now() - pg_stat_activity.query_start > interval '30 seconds'"
```
- Database unreachable: Go to Step 4C (Database Issue)
- Connections exhausted: Go to Step 4D (Connection Pool)
- Long-running queries: Go to Step 4E (Query Performance)
- NO database issues: Continue

**Check application logs for error patterns:**
```bash
# Recent error logs
kubectl logs -n payments deploy/payment-service --since=10m | grep -i error | tail -20

# Error distribution by type
kubectl logs -n payments deploy/payment-service --since=10m | grep -i error | sort | uniq -c | sort -rn
```

### Step 4A: Deployment Rollback

If the error rate increase correlates with a recent deployment:

```bash
# Check deployment history
kubectl rollout history deployment/payment-service -n payments

# Rollback to previous version
kubectl rollout undo deployment/payment-service -n payments

# Or use ArgoCD
argocd app rollback payment-service
```

Monitor the error rate for 5 minutes after rollback. If the error rate returns to baseline, the deployment caused the issue. Create a ticket to investigate the failed deployment.

### Step 4B: Upstream Payment Processor Failure

If the payment processor is returning errors:

1. Confirm on the processor's status page
2. If the processor has a secondary endpoint or failover:
   ```bash
   # Switch to backup payment processor
   kubectl set env deployment/payment-service -n payments PAYMENT_PROCESSOR=adyen
   ```
3. If no failover is available:
   - Enable the payment retry queue (delayed processing)
   - Update the status page: "Payment processing may be delayed"
   - Notify the business team about potential revenue impact
4. Monitor the processor's status page for resolution

### Step 4C: Database Issue

If the database is unreachable:

1. Check the RDS console for instance status: [AWS Console link]
2. Check for ongoing maintenance or failover events
3. If the primary has failed, verify that failover to the replica has occurred
4. If failover has not occurred:
   ```bash
   # Force RDS failover
   aws rds reboot-db-instance --db-instance-identifier payments-prod --force-failover
   ```
5. After database recovery, restart the payment service pods:
   ```bash
   kubectl rollout restart deployment/payment-service -n payments
   ```

### Step 4D: Connection Pool Exhaustion

If database connections are exhausted:

1. Identify the source of connection leaks:
   ```bash
   kubectl exec -n payments deploy/payment-service -- \
     psql $DATABASE_URL -c "SELECT client_addr, count(*) FROM pg_stat_activity GROUP BY client_addr ORDER BY count DESC"
   ```
2. Restart affected pods to release connections:
   ```bash
   kubectl rollout restart deployment/payment-service -n payments
   ```
3. If connections are legitimately needed, increase the pool size:
   ```bash
   kubectl set env deployment/payment-service -n payments DB_POOL_SIZE=50
   ```

### Step 4E: Query Performance

If long-running queries are causing issues:

1. Identify and terminate blocking queries:
   ```bash
   kubectl exec -n payments deploy/payment-service -- \
     psql $DATABASE_URL -c "SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE state = 'active' AND now() - query_start > interval '60 seconds'"
   ```
2. Monitor for recurrence
3. Create a ticket to investigate and optimise the problematic query

### Step 5: Verify Recovery

After applying mitigation:

1. Monitor the error rate dashboard for 10 minutes
2. Verify the error rate has returned to baseline (< 1%)
3. Run a synthetic checkout test to confirm end-to-end functionality
4. Check that the error budget consumption rate has returned to normal

### Step 6: Post-Incident

1. Update the incident status to "Resolved" in Slack
2. Update the status page
3. Notify stakeholders of resolution
4. Schedule a post-mortem within 48 hours
5. Create tickets for any follow-up work identified during the incident

---

### Escalation Contacts

| Role | Contact | When to Escalate |
|---|---|---|
| Payment Service Tech Lead | @tech-lead (PagerDuty) | Complex technical issue |
| Database Admin | @dba-oncall (PagerDuty) | Database-specific issues |
| VP Engineering | @vp-eng (phone) | SEV1 lasting > 30 minutes |
| Payment Processor Support | Stripe: support@stripe.com | Processor-side issues |
