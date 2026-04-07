# SRE Practices

## Overview

Site Reliability Engineering (SRE), pioneered by Google, provides a concrete framework for operating reliable systems at scale. This file covers SRE concepts including SLOs, error budgets, toil reduction, and reliability practices for DevOps interviews.

---

### Q1. What are SLOs, SLIs, and SLAs, and how do they relate?

**Answer:**

These three concepts form a hierarchy for defining and measuring service reliability.

**Service Level Indicators (SLIs)** are quantitative measures of service behaviour. An SLI is a carefully defined metric that captures an aspect of the service that users care about. Common SLIs include availability (percentage of successful requests), latency (percentage of requests served within a threshold), throughput (requests successfully processed per second), and correctness (percentage of responses that return the right data).

An effective SLI is measured from the user's perspective, not the server's. Measuring availability at the load balancer (where users connect) is more meaningful than measuring it at the application server (where internal health checks might succeed even when users experience errors).

**Service Level Objectives (SLOs)** are target values for SLIs. An SLO states that a specific SLI should meet a specific threshold over a specific time window. For example: "99.9% of HTTP requests will return a successful response within 500ms, measured over a rolling 30-day window."

SLOs should be set based on user expectations and business requirements, not on what the system currently achieves. An SLO of 99.9% is not the same as saying the system is currently 99.9% reliable; it is a commitment to maintain that level.

**Service Level Agreements (SLAs)** are contractual commitments between a service provider and its customers, with consequences (usually financial) for violation. SLAs are typically less strict than SLOs because violating an SLA has business consequences. If the SLO is 99.9%, the SLA might be 99.5%, providing a buffer.

```
SLI: percentage of requests returning 200 in under 500ms
SLO: 99.9% of requests over 30 days
SLA: 99.5% of requests over 30 days (with financial penalty for breach)
```

The relationship is: SLIs measure behaviour, SLOs set targets for SLIs, and SLAs commit to SLOs with business consequences.

---

### Q2. What is an error budget and how does it drive engineering decisions?

**Answer:**

An error budget is the inverse of an SLO. If the SLO is 99.9% availability, the error budget is 0.1% unavailability. Over a 30-day month, this translates to approximately 43 minutes of allowed downtime or equivalent error rate.

The error budget serves as a shared currency between reliability and velocity. As long as the error budget is not exhausted, the team has "budget" to spend on risky activities: deploying new features, performing migrations, running experiments. When the error budget is consumed (the service is less reliable than the SLO target), the team should prioritise reliability work over feature development.

**Error budget policy** is a documented agreement between the development team and SRE team (or product and engineering leadership) that defines what happens when the error budget is consumed:

- **Budget remaining**: Normal feature development proceeds. Deployments happen at normal frequency.
- **Budget approaching exhaustion (< 25% remaining)**: Increase deployment scrutiny. Run more thorough testing. Avoid risky changes.
- **Budget exhausted**: Freeze feature deployments. All engineering effort focuses on reliability improvements: fixing the issues that consumed the budget, adding monitoring, improving rollback capability.

The power of error budgets is that they transform reliability discussions from subjective arguments into data-driven decisions. Instead of debating whether the system is "reliable enough," teams can point to the error budget: "We have consumed 80% of our error budget this month, so we should focus on reliability."

Error budgets also prevent over-engineering reliability. If the error budget is consistently unused (the service is much more reliable than the SLO requires), it suggests the team could deploy more aggressively or relax testing requirements to increase velocity without impacting user experience.

---

### Q3. What is toil and how do SRE teams manage it?

**Answer:**

Toil is work that is manual, repetitive, automatable, tactical, devoid of enduring value, and scales linearly with service growth. Google's SRE practice recommends that SRE teams spend no more than 50% of their time on toil, with the remainder dedicated to engineering work that reduces future toil.

**Examples of toil**: manually scaling infrastructure for predicted traffic spikes, manually reviewing and approving routine deployments, manually creating user accounts or adjusting permissions, manually investigating and closing known-false alerts, and manually updating certificates.

**Examples of engineering work that reduces toil**: building auto-scaling that eliminates manual scaling, building self-service deployment pipelines that eliminate manual approvals, building automated certificate renewal, and improving monitoring to eliminate false alerts.

**Measuring toil** requires tracking how engineers spend their time. Common approaches include time tracking (engineers log time spent on toil versus project work), interrupt tracking (counting tickets, pages, and manual tasks per shift), and task analysis (categorising each task as toil or engineering).

**Reducing toil** follows a prioritisation framework:
1. Identify the highest-volume toil tasks
2. Estimate the cost of each task (time per occurrence multiplied by frequency)
3. Estimate the cost of automating each task
4. Prioritise automation projects by ROI (cost saved versus implementation effort)
5. Build automation iteratively, starting with the highest-impact tasks

**The toil budget** concept sets an explicit limit on acceptable toil. If a team exceeds the toil budget, management must either reduce the team's operational responsibilities or invest in automation to bring toil below the budget. This prevents the common failure mode where toil gradually increases until the team spends all its time on manual work and has no capacity for improvement.

---

### Q4. How do you design SLOs for a microservices system?

**Answer:**

Designing SLOs for microservices requires understanding user journeys, dependency chains, and the distinction between internal and external SLOs.

**Start with user journeys**, not individual services. Users care about end-to-end experiences like "I can search for products and see results in under 2 seconds" or "I can complete a purchase without errors." These journeys span multiple services.

**Map journeys to services**: A "product search" journey might involve the API gateway, search service, product service, and image service. The end-to-end SLO must account for the latency and error contributions of all services in the chain.

**Set SLOs from the outside in**: Define the external SLO first (what users experience), then derive internal SLOs for each service that support the external SLO. If the external latency SLO is 2 seconds for search, and the journey traverses 4 services, each service might need a latency SLO of 300-400ms to allow headroom.

**SLO specification template**:

| Component | SLI | SLO Target | Measurement |
|---|---|---|---|
| Search API (external) | Successful responses under 2s | 99.9% | Load balancer metrics |
| Search Service | Successful responses under 400ms | 99.95% | Prometheus metrics |
| Product Service | Successful responses under 300ms | 99.95% | Prometheus metrics |
| Search Index | Query latency under 200ms | 99.99% | Elasticsearch metrics |

**Internal SLOs are typically stricter** than external SLOs because each service in the chain contributes to the overall error budget. If each of 4 services has a 99.9% SLO, the compound availability is approximately 99.6% (0.999^4), which may not meet the external SLO.

**Iterate on SLOs**: Start with conservative targets based on current performance, then tighten them as reliability improves. SLOs that are never breached may be too lenient; SLOs that are constantly breached may be unrealistic. The sweet spot is SLOs that are occasionally challenged, driving meaningful reliability investment.

---

### Q5. What is the difference between proactive and reactive reliability engineering?

**Answer:**

Reactive reliability engineering responds to incidents after they occur. Proactive reliability engineering prevents incidents before they occur. A mature SRE practice balances both, with an increasing emphasis on proactive work as the organisation matures.

**Reactive practices** include incident response (detecting and resolving production issues), post-mortem analysis (understanding why incidents occurred), and bug fixes (addressing the specific code or configuration that caused an incident).

**Proactive practices** include capacity planning (ensuring sufficient resources for projected growth), chaos engineering (intentionally testing failure scenarios), load testing (validating performance under expected and peak load), dependency analysis (identifying and mitigating single points of failure), architecture review (evaluating system design for reliability risks), and toil automation (eliminating manual operational tasks).

**The maturity progression** typically follows this path:

1. **Reactive only**: The team spends most of its time responding to incidents. No time for proactive work.
2. **Reactive with learning**: Post-mortems are conducted and action items are completed, reducing incident recurrence.
3. **Balanced**: The team allocates dedicated time for proactive work (20-30% of capacity). Incident frequency decreases.
4. **Proactive dominant**: Most reliability work is proactive. Incidents are rare and quickly resolved. The team focuses on capacity planning, chaos engineering, and architecture improvements.

The key enabler for moving from reactive to proactive is reducing toil and incident volume enough that the team has capacity for proactive work. This often requires executive support to protect engineering time from feature requests.

---

### Q6. How do you implement capacity planning for production services?

**Answer:**

Capacity planning ensures that production services have sufficient resources to handle current and projected demand. Running out of capacity causes outages; over-provisioning wastes money.

**Demand forecasting** uses historical data to predict future resource requirements. Analyse traffic patterns over different time horizons: hourly (daily peaks), weekly (weekday versus weekend), monthly (month-end processing), and annually (seasonal trends, growth rate). Use this data to project future demand.

**Load testing** establishes the relationship between traffic volume and resource consumption. By load testing at various traffic levels, you can determine how many requests per second each instance can handle, the CPU and memory requirements per request, and the point at which performance degrades.

**Capacity metrics** to track include current utilisation as a percentage of maximum capacity, headroom (how much additional traffic can be handled without degradation), time to exhaustion (when current growth rate will exhaust available capacity), and cost per unit of capacity.

**Auto-scaling** provides dynamic capacity adjustment but has limitations: scaling takes time (minutes for VMs, seconds for containers), and there is usually a maximum scaling limit. Capacity planning ensures that the base capacity and scaling configuration can handle both expected demand and reasonable traffic spikes.

**Capacity planning process**:
1. Measure current utilisation and growth rate
2. Forecast demand for the planning horizon (typically 3-12 months)
3. Identify the binding constraint (CPU, memory, database connections, network)
4. Determine the capacity additions needed to maintain target headroom (typically 30-50%)
5. Plan and execute capacity additions (provision resources, adjust auto-scaling limits)
6. Validate through load testing

---

### Q7. What is an error budget policy and how do you enforce it?

**Answer:**

An error budget policy is a formal document that defines the actions taken when a service's error budget is consumed. It creates a shared agreement between development and operations teams about the balance between reliability and feature velocity.

A well-designed error budget policy includes the following sections:

**SLO definition**: The specific SLIs, targets, and measurement windows for the service.

**Budget calculation**: How the remaining error budget is calculated and displayed. Typically shown as a dashboard with remaining budget percentage and projected exhaustion date.

**Escalation thresholds**:

| Budget Remaining | Status | Actions |
|---|---|---|
| > 50% | Healthy | Normal development velocity |
| 25-50% | Warning | Review recent deployments, increase testing |
| 10-25% | Critical | Reduce deployment frequency, conduct reliability review |
| 0-10% | Budget exhausted | Feature freeze, all efforts on reliability |

**Feature freeze criteria**: What exactly is frozen (new features only, or all changes?), what exceptions are allowed (security patches, reliability fixes), who can approve exceptions, and the criteria for lifting the freeze.

**Enforcement mechanisms**: Automated dashboards that show budget status, automated pipeline gates that block deployments when budget is exhausted (with override capability for emergencies), regular (weekly) review meetings between development and SRE teams, and executive sponsorship for the policy.

**The most common failure mode** is that the error budget policy exists on paper but is not enforced. When the budget is exhausted, leadership overrides the freeze because feature deadlines are pressing. This undermines the entire SLO framework because teams learn that error budgets have no real consequences. Successful enforcement requires executive commitment to the principle that reliability is a feature.

---

### Q8. How do SRE practices handle service dependencies?

**Answer:**

Service dependencies are a major source of reliability risk. When Service A depends on Service B, Service A's reliability cannot exceed Service B's reliability without mitigation. SRE practices address this through dependency mapping, graceful degradation, and dependency SLOs.

**Dependency mapping** identifies all upstream and downstream dependencies for each service. This includes synchronous dependencies (API calls), asynchronous dependencies (message queues), data dependencies (shared databases, caches), and infrastructure dependencies (DNS, load balancers, cloud services).

**Graceful degradation** ensures that a service can continue functioning (possibly with reduced capability) when a dependency is unavailable. Patterns include circuit breakers (stop calling a failing dependency and return a fallback response), caching (serve cached data when the source is unavailable), timeout and retry (limit the time spent waiting for slow dependencies), and feature degradation (disable non-essential features that depend on the failed service).

```python
# Circuit breaker pattern
from circuitbreaker import circuit

@circuit(failure_threshold=5, recovery_timeout=30)
def call_recommendation_service(user_id):
    response = requests.get(f"{RECO_URL}/recommendations/{user_id}", timeout=2)
    return response.json()

def get_product_page(product_id, user_id):
    product = product_service.get(product_id)  # Critical dependency
    try:
        recommendations = call_recommendation_service(user_id)
    except CircuitBreakerError:
        recommendations = get_default_recommendations()  # Graceful degradation
    return render(product, recommendations)
```

**Dependency SLOs** set reliability expectations between services. If Service A requires 99.9% availability from Service B, this is documented as a dependency SLO. Service B's team is responsible for meeting this SLO, and the teams jointly review compliance.

**Blast radius analysis** evaluates the impact of each dependency failure. A failure in the authentication service affects all services, while a failure in the recommendation service affects only the product page. This analysis informs investment priorities: dependencies with a large blast radius receive more reliability investment.

---

### Q9. What is the role of load testing in SRE?

**Answer:**

Load testing validates that a service can handle expected and peak traffic levels while meeting its SLOs. It is a proactive reliability practice that prevents performance-related incidents.

**Types of load tests:**

**Baseline test**: Run at normal expected traffic to establish performance baselines (latency, throughput, resource utilisation). These baselines are used for comparison in future tests and for anomaly detection.

**Stress test**: Gradually increase traffic beyond normal levels to find the breaking point. This reveals the maximum capacity of the service and how it degrades under overload (graceful degradation versus catastrophic failure).

**Spike test**: Suddenly apply a large traffic increase to test auto-scaling and circuit breaker behaviour. This simulates viral content, flash sales, or DDoS attacks.

**Soak test**: Run at moderate traffic for an extended period (hours or days) to detect memory leaks, connection pool exhaustion, and other time-dependent issues.

**Tools:**

```javascript
// k6 load test example
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '2m', target: 100 },   // Ramp up to 100 users
    { duration: '5m', target: 100 },   // Stay at 100 users
    { duration: '2m', target: 500 },   // Ramp up to 500 users
    { duration: '5m', target: 500 },   // Stay at 500 users
    { duration: '2m', target: 0 },     // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(99)<500'],   // 99th percentile under 500ms
    http_req_failed: ['rate<0.01'],     // Error rate under 1%
  },
};

export default function () {
  const res = http.get('https://api.example.com/products');
  check(res, { 'status is 200': (r) => r.status === 200 });
  sleep(1);
}
```

**Integrating load tests into the SDLC**: Run baseline load tests as part of the CI/CD pipeline (against staging). Run stress and spike tests before major releases or traffic events. Run soak tests weekly or monthly. Compare results against SLO thresholds and fail the pipeline if performance regresses.

---

### Q10. How do you balance reliability investment with feature development?

**Answer:**

Balancing reliability and feature work is one of the most important organisational challenges in SRE. Error budgets provide the primary mechanism, but additional practices support this balance.

**Error budgets as a decision framework**: When the error budget is healthy, the team prioritises feature development. When the budget is consumed, the team prioritises reliability work. This creates a self-regulating system where reliability investment increases automatically when reliability degrades.

**Dedicated reliability allocation**: Reserve a fixed percentage of engineering capacity (typically 20-30%) for reliability work regardless of error budget status. This ensures continuous investment in proactive reliability even when the service is healthy.

**Reliability reviews**: Conduct quarterly reliability reviews that assess SLO compliance trends, error budget consumption patterns, incident frequency and severity, technical debt that affects reliability, and upcoming changes that may impact reliability (traffic growth, new features, migrations).

**Business case for reliability**: Frame reliability in business terms. Calculate the cost of downtime (lost revenue, customer churn, support costs, reputation damage) and compare it to the cost of reliability investment. A service generating $1M per hour in revenue that achieves 99.9% instead of 99.0% saves $650K per month in avoided downtime.

**Product and engineering alignment**: Include reliability requirements in product planning. When a product team plans a feature, the reliability implications (increased traffic, new dependencies, data migration) should be part of the planning discussion, not an afterthought.

The most effective organisations treat reliability as a feature, not a cost. They invest in reliability proactively because they understand that reliability directly impacts user experience, customer retention, and business outcomes.
