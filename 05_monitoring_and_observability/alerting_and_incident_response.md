# Alerting and Incident Response

## Overview

Effective alerting and incident response processes are critical for maintaining service reliability. This file covers alerting strategies, incident management frameworks, and on-call practices for DevOps interviews.

---

### Q1. What makes a good alerting strategy?

**Answer:**

A good alerting strategy minimises the time between a problem occurring and the right person being notified, while avoiding alert fatigue that causes real alerts to be ignored. The key principles are alerting on user-facing symptoms rather than internal causes, providing actionable context in every alert, using appropriate severity levels, and continuously tuning alerts based on feedback.

Alerts should be based on Service Level Objectives (SLOs). If the SLO for an API is 99.9% availability, the alerting threshold should be calibrated to fire when the error rate threatens to consume the error budget. Multi-burn-rate alerts, described in Google's SRE book, provide a framework for this. A fast burn rate (14.4x the budget consumption rate over 1 hour) triggers an immediate page. A slow burn rate (1x over 3 days) triggers a lower-severity notification.

Every alert must have an owner (which team is responsible), a runbook (what to do when this alert fires), and a defined response time. Alerts without runbooks waste time because responders must figure out what the alert means and how to respond. Alerts without owners are nobody's responsibility.

Alert routing should use escalation paths. The primary on-call engineer is notified first. If they do not acknowledge within a defined window (typically 5-15 minutes), the alert escalates to the secondary on-call, then to the team lead, then to the engineering manager. Tools like PagerDuty, OpsGenie, and Grafana OnCall manage this escalation automatically.

Regular alert review (monthly or quarterly) ensures that alerts remain relevant. Review the alert firing history: alerts that fire frequently without resulting in action should be tuned or removed. Alerts that never fire should be tested to verify they work.

---

### Q2. What is an incident management process?

**Answer:**

An incident management process provides a structured approach to detecting, responding to, and recovering from service disruptions. A well-defined process reduces mean time to recovery by eliminating confusion about roles and procedures during high-stress situations.

**Detection** is the first phase. Incidents are detected through monitoring alerts, customer reports, synthetic monitoring failures, or manual observation. The incident is declared by setting a severity level and creating an incident channel.

**Roles** should be assigned immediately. The Incident Commander (IC) coordinates the response and makes decisions. The Communications Lead handles stakeholder updates. Technical responders investigate and implement fixes. The Scribe documents the timeline and decisions. In small teams, one person may fill multiple roles.

**Communication** during an incident follows a defined cadence. Internal stakeholders receive updates every 15-30 minutes. External customers are updated through a status page. All communication flows through the IC to avoid conflicting information.

**Resolution** follows the principle of restoring service first, then investigating root cause. The fastest path to restoration (rolling back, scaling up, failover, disabling a feature flag) takes priority over understanding why the problem occurred.

**Post-incident** activities include a blameless post-mortem (within 48 hours), action items to prevent recurrence, and a review of the incident response process itself.

```
Detection --> Declaration --> Role Assignment --> Investigation
     --> Mitigation --> Resolution --> Post-mortem --> Improvement
```

**Severity levels** define the response urgency:

| Severity | Definition | Response |
|---|---|---|
| SEV1 | Complete service outage, data loss risk | All hands, executive notification |
| SEV2 | Major feature unavailable, significant user impact | On-call + additional engineers |
| SEV3 | Minor feature degraded, limited user impact | On-call engineer |
| SEV4 | Cosmetic issue, no user impact | Normal business hours |

---

### Q3. How do you implement on-call practices that are sustainable?

**Answer:**

On-call is a necessary part of operating reliable services, but poorly designed on-call practices lead to burnout, attrition, and ultimately worse reliability. Sustainable on-call requires attention to rotation design, compensation, workload management, and continuous improvement.

**Rotation design** should ensure adequate rest between shifts. A common pattern is one week on-call followed by one or more weeks off. The rotation should include at least 4-6 people to avoid excessive burden on any individual. Primary and secondary on-call roles provide backup when the primary is unavailable or overwhelmed.

**Compensation** for on-call varies by organisation but should acknowledge the disruption. Common approaches include additional pay for on-call shifts, compensatory time off after disruptive incidents, and time-in-lieu for overnight pages.

**Workload management** targets a maximum of two pages per on-call shift as a healthy threshold. If a rotation regularly exceeds this, the team should invest in reliability improvements to reduce alert volume. Google's SRE practice recommends that if operational load (including on-call) exceeds 50% of a team's time, the team should push back on feature work to invest in reliability.

**Runbooks and documentation** reduce the stress and skill requirements of on-call. Every alert should link to a runbook that guides the responder through diagnosis and mitigation. Runbooks should be tested and updated regularly.

**Post-on-call review** at the end of each shift identifies pages that could be eliminated (automate the response), alerts that should be tuned (reduce false positives), runbooks that need updating, and reliability improvements to prevent recurrence.

**Tooling** for on-call includes paging systems (PagerDuty, OpsGenie), incident management platforms (incident.io, FireHydrant), communication tools (Slack/Teams with dedicated incident channels), and documentation platforms (Confluence, Notion, or Git-based wikis).

---

### Q4. What is a blameless post-mortem and how do you facilitate one?

**Answer:**

A blameless post-mortem is a structured meeting held after an incident to understand what happened, why it happened, and how to prevent it from happening again. The "blameless" aspect means focusing on systemic factors rather than individual mistakes.

**Preparation** (before the meeting): The incident scribe or a designated author prepares a post-mortem document with a timeline of events (reconstructed from logs, monitoring data, and chat transcripts), impact assessment (duration, affected users, business impact), and preliminary contributing factors.

**Facilitation** (during the meeting): The facilitator guides the discussion through the timeline, asking clarifying questions and ensuring all perspectives are heard. The facilitator redirects blame-oriented language ("you should have...") toward systemic language ("what made it difficult to..."). The goal is to identify contributing factors at each level: process, tooling, documentation, training, and system design.

**Contributing factor analysis** goes beyond surface-level causes. If the root cause was "an engineer deployed a bad configuration," the analysis digs deeper: Why was the bad configuration not caught by validation? Why did the deployment pipeline not include a canary phase? Why was the monitoring not sensitive enough to detect the issue sooner?

**Action items** are the most important output. Each action item should be specific (not "improve monitoring" but "add an alert for cache hit rate below 90%"), assignable (has a named owner), and time-bound (has a target date). Action items are tracked in the team's issue tracker and reviewed in regular meetings.

**Publishing** the post-mortem report internally (with appropriate redaction of sensitive details) promotes learning across the organisation. Other teams can learn from the incident without experiencing it themselves.

**Anti-patterns** to avoid: conducting post-mortems only for major incidents (minor incidents often have the most actionable learnings), assigning blame to individuals, failing to track and complete action items, and treating post-mortems as punitive rather than learning opportunities.

---

### Q5. How do you design dashboards for operational visibility?

**Answer:**

Effective dashboards provide at-a-glance understanding of system health and support rapid diagnosis during incidents. Dashboard design requires attention to information hierarchy, audience, and visual clarity.

**Dashboard hierarchy** organises dashboards from high-level to detailed:

**Executive/status dashboard**: Shows overall service health (green/yellow/red), SLO compliance, and key business metrics. Designed for non-technical stakeholders and status pages.

**Service overview dashboard**: Shows RED metrics (Rate, Errors, Duration) for a specific service, along with dependency health and deployment markers. This is the starting point for on-call investigation.

**Detailed debugging dashboard**: Shows granular metrics for a specific component (database query latency, cache hit rates, queue depths). Used during active investigation.

**Infrastructure dashboard**: Shows node health, resource utilisation, and cluster capacity. Used for capacity planning and infrastructure troubleshooting.

**Design principles:**
- Group related metrics together (request metrics in one row, resource metrics in another)
- Use consistent colour coding (green for healthy, yellow for warning, red for critical)
- Include time-range selectors and annotation overlays (deployments, incidents)
- Show context: include SLO lines on latency graphs, capacity limits on resource graphs
- Avoid clutter: each panel should communicate one clear message
- Use thresholds and colour changes to draw attention to anomalies

**Common mistakes**: Dashboards with too many panels (information overload), dashboards that show metrics without context (what is "normal"?), dashboards that are never updated as the system evolves, and dashboards that are not used during incidents (indicating they do not contain useful information).

---

### Q6. How do you handle alert fatigue?

**Answer:**

Alert fatigue occurs when on-call engineers receive so many alerts that they become desensitised and begin ignoring or dismissing alerts without proper investigation. This is dangerous because real critical alerts get lost in the noise.

**Measure alert volume**: Track the number of alerts per on-call shift, the number that required action versus those that resolved automatically, and the time spent investigating alerts. If the majority of alerts do not require human action, the alerting system needs tuning.

**Eliminate noisy alerts**: Review each alert that fires and ask: "Did this alert result in a human taking an action they would not have otherwise taken?" If the answer is consistently no, the alert should be removed, reclassified, or aggregated.

**Aggregate related alerts**: When a single root cause triggers multiple alerts (a database failure causes alerts from every service that depends on it), use alert grouping and inhibition to present a single notification rather than a flood.

**Use appropriate severity levels**: Not every alert needs to page someone immediately. Classify alerts as pages (requires immediate response), notifications (should be reviewed during business hours), or informational (visible on dashboards but no notification).

**Implement alert deduplication and suppression**: If the same alert fires repeatedly within a short window, send a single notification with a count rather than individual pages. Suppress alerts during known maintenance windows.

**Fix the underlying issues**: The most effective way to reduce alert volume is to fix the reliability issues that cause alerts. Track the top alert sources each month and invest engineering time in addressing them.

**Regular alert review**: Conduct monthly reviews of alert firing frequency, false positive rate, and response outcomes. Remove or tune alerts that consistently fire without resulting in useful action.

---

### Q7. What is chaos engineering and how does it relate to incident preparedness?

**Answer:**

Chaos engineering is the discipline of experimenting on a system to build confidence in its ability to withstand turbulent conditions in production. By intentionally introducing failures, teams discover weaknesses before they cause real incidents.

**The chaos engineering process** follows a scientific method. Form a hypothesis ("the API service continues serving requests when one of its three database replicas fails"). Design an experiment that tests the hypothesis (terminate one database replica). Run the experiment in a controlled environment. Observe the results. If the hypothesis is disproved (the service did not handle the failure gracefully), fix the weakness and re-test.

**Types of chaos experiments:**
- **Infrastructure**: Terminate instances, fill disks, introduce network latency or packet loss, exhaust CPU
- **Application**: Inject errors in service calls, introduce latency in dependencies, return unexpected responses
- **Platform**: Kill Kubernetes pods, drain nodes, simulate AZ failures

**Tools:**
- Chaos Monkey (Netflix): randomly terminates instances
- Litmus Chaos (CNCF): Kubernetes-native chaos engineering
- Gremlin: commercial chaos engineering platform
- Toxiproxy: simulates network conditions between services

**Relationship to incident preparedness**: Chaos experiments reveal gaps in monitoring (did we detect the failure?), alerting (did the right alert fire?), runbooks (did the runbook cover this scenario?), automation (did auto-scaling and self-healing work?), and team readiness (did the team respond effectively?).

**GameDays** are organised events where teams run chaos experiments while observing the response. They serve as training exercises for incident response and as validation of system resilience. GameDays should be planned, scoped, and have a clear rollback plan.

**Best practices**: Start with small, well-understood experiments. Run in staging before production. Have a kill switch to stop the experiment if unexpected impact occurs. Document findings and create action items for discovered weaknesses.

---

### Q8. How do you implement SLO-based alerting?

**Answer:**

SLO-based alerting uses Service Level Objectives to determine when to alert, rather than arbitrary thresholds. This approach ensures that alerts fire when users are actually affected, reducing false positives and aligning alerting with business impact.

**The concept**: An SLO defines the target reliability for a service (for example, 99.9% of requests succeed within 500ms over a rolling 30-day window). The error budget is the inverse: 0.1% of requests can fail without violating the SLO. Over 30 days, this is approximately 43 minutes of allowed downtime.

**Burn rate** is the rate at which the error budget is being consumed. A burn rate of 1x means the budget will be exactly exhausted at the end of the window. A burn rate of 10x means the budget will be exhausted in 1/10 of the window (3 days instead of 30).

**Multi-window burn rate alerts** trigger at different urgency levels based on how fast the budget is being consumed:

| Burn Rate | Window | Budget Exhaustion | Severity |
|---|---|---|---|
| 14.4x | 1 hour | 2 days | Page |
| 6x | 6 hours | 5 days | Page |
| 1x | 3 days | 30 days | Ticket |

```promql
# 14.4x burn rate over 1 hour (long window) AND 5 minutes (short window)
(
  sum(rate(http_requests_total{status=~"5.."}[1h]))
  / sum(rate(http_requests_total[1h]))
) > (14.4 * 0.001)
and
(
  sum(rate(http_requests_total{status=~"5.."}[5m]))
  / sum(rate(http_requests_total[5m]))
) > (14.4 * 0.001)
```

The short window (`5m`) prevents alerting on historical problems that have already been resolved. The long window (`1h`) prevents alerting on very brief spikes.

**Benefits**: Alerts are directly tied to user impact. Brief spikes that do not threaten the SLO do not page anyone. Sustained degradation that threatens the SLO triggers a response proportional to the urgency.

---

### Q9. What tools and platforms are used for incident management?

**Answer:**

Modern incident management involves a stack of tools that support detection, communication, coordination, and post-incident learning.

**Paging and escalation**: PagerDuty, OpsGenie (Atlassian), and Grafana OnCall route alerts to on-call engineers, manage escalation paths, and track acknowledgement and resolution. These tools integrate with monitoring platforms (Prometheus, Datadog) and communication tools (Slack, Teams).

**Incident coordination**: incident.io, FireHydrant, and Rootly provide dedicated incident management platforms that automate incident creation, role assignment, status updates, and post-mortem generation. They integrate with Slack to manage incidents entirely within chat.

**Status pages**: Statuspage (Atlassian), Cachet, and Instatus provide external communication during incidents. They display current service status, planned maintenance, and incident history.

**Communication**: Slack and Microsoft Teams serve as the primary communication platform during incidents. Dedicated incident channels are created automatically when an incident is declared, and relevant responders are invited.

**Documentation**: Confluence, Notion, or Git-based wikis store runbooks, post-mortem reports, and operational documentation.

**The ideal workflow**: monitoring detects an anomaly and pages the on-call engineer through PagerDuty. The engineer acknowledges and creates an incident in incident.io, which automatically creates a Slack channel, updates the status page, and assigns roles. The team resolves the incident. incident.io generates a post-mortem template populated with the timeline from the Slack channel.

---

### Q10. How do you measure the effectiveness of your incident response process?

**Answer:**

Measuring incident response effectiveness requires tracking both quantitative metrics and qualitative indicators.

**Mean Time to Detect (MTTD)** measures how quickly incidents are identified after they begin. A low MTTD indicates effective monitoring and alerting. Target: under 5 minutes for critical services.

**Mean Time to Acknowledge (MTTA)** measures how quickly the on-call engineer responds to an alert. This reflects on-call process effectiveness and tooling. Target: under 5 minutes.

**Mean Time to Mitigate/Resolve (MTTM/MTTR)** measures how quickly service is restored. This reflects the effectiveness of runbooks, tooling, and team expertise. Track both mitigation (service restored, even if temporarily) and resolution (root cause addressed).

**Incident frequency** tracks the number of incidents per period, broken down by severity. Trending downward indicates improving reliability. Trending upward requires investigation.

**Post-mortem action item completion rate** measures whether the organisation follows through on post-incident improvements. A high completion rate indicates a learning culture. A low rate indicates that post-mortems are performative.

**Alert-to-incident ratio** measures how many alerts result in declared incidents. A very high ratio (many alerts per incident) suggests alert fatigue. A very low ratio (incidents without preceding alerts) suggests monitoring gaps.

**Escalation rate** tracks how often incidents escalate beyond the primary on-call engineer. Frequent escalation may indicate skill gaps, inadequate runbooks, or misrouted alerts.

**Customer-reported incidents** as a percentage of all incidents measures monitoring effectiveness. If customers report incidents before monitoring detects them, there are observability gaps.

Review these metrics monthly and use them to identify improvement opportunities. Improvements might include better monitoring, improved runbooks, additional training, or system reliability investments.
