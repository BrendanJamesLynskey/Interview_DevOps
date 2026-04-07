# Problem 01: DevOps Transformation Plan

## Problem Statement

You are a newly hired DevOps lead at a mid-sized financial services company (500 engineers). The company currently operates with separate development, QA, and operations teams. Deployments happen monthly through a manual change advisory board (CAB) process, and the average lead time from code commit to production is six weeks. The CEO has asked you to create a DevOps transformation plan to reduce lead time to under one week within 18 months.

Design a phased transformation plan that addresses people, processes, and technology.

---

## Worked Solution

### Step 1: Assess the Current State

Before proposing changes, conduct a thorough assessment of the current delivery pipeline using value stream mapping.

- Map the end-to-end flow from feature request to production deployment
- Measure processing time and wait time at each stage
- Identify the top three bottlenecks (likely: manual testing, CAB approval, manual deployment)
- Survey teams on pain points and collaboration patterns
- Assess the current Westrum culture type (likely bureaucratic in a financial services company)
- Document existing tooling, skills, and technical debt

**Expected findings:**

| Stage | Processing Time | Wait Time |
|---|---|---|
| Requirements | 2 days | 5 days |
| Development | 5 days | 2 days |
| Code review | 1 day | 3 days |
| QA testing | 3 days | 7 days |
| CAB approval | 1 hour | 5 days |
| Deployment | 4 hours | 3 days |
| **Total** | **~11 days** | **~25 days** |

The total lead time is approximately 36 days, with wait time accounting for 70% of the total.

### Step 2: Define Target Metrics

Establish DORA metrics as the primary measures of success:

- **Deployment frequency**: from monthly to weekly (Phase 1), then daily (Phase 2)
- **Lead time**: from 6 weeks to 2 weeks (Phase 1), then under 1 week (Phase 2)
- **MTTR**: from 4 hours to under 1 hour
- **Change failure rate**: from 25% to under 10%

### Step 3: Phase 1 -- Foundation (Months 1-6)

**People:**
- Select two pilot teams (8-10 engineers each) from willing volunteers
- Restructure pilots as cross-functional teams with embedded dev, QA, and ops members
- Hire or designate a platform engineering team (3-4 engineers) to build shared tooling
- Begin training programmes on CI/CD, IaC, and cloud-native practices

**Process:**
- Replace CAB with automated pipeline gates for pilot teams
- Implement trunk-based development with short-lived feature branches
- Introduce blameless post-mortems for all production incidents
- Establish a weekly deployment cadence for pilot teams

**Technology:**
- Implement a CI pipeline (GitHub Actions or GitLab CI) for pilot teams
- Set up automated unit and integration testing
- Introduce infrastructure as code (Terraform) for pilot team environments
- Deploy basic monitoring (Prometheus and Grafana) for pilot services
- Implement a container registry and Docker-based builds

### Step 4: Phase 2 -- Expansion (Months 7-12)

**People:**
- Expand to 6-8 teams using lessons from the pilot
- Pilot team members serve as coaches and ambassadors
- Establish communities of practice for CI/CD, IaC, and monitoring
- Transition the operations team toward platform engineering roles

**Process:**
- Implement continuous delivery with automated staging deployments
- Introduce canary deployments for production releases
- Automate compliance checks using policy-as-code (OPA/Sentinel)
- Implement automated security scanning (SAST, dependency scanning) in pipelines

**Technology:**
- Build a self-service platform for environment provisioning
- Implement GitOps for Kubernetes deployments (ArgoCD)
- Deploy distributed tracing (Jaeger/OpenTelemetry) for microservices
- Establish a centralised logging platform (ELK or similar)

### Step 5: Phase 3 -- Maturity (Months 13-18)

**People:**
- Complete organisation-wide rollout
- All teams operate with cross-functional ownership
- Platform team operates as an internal product team
- Regular DevOps maturity assessments across all teams

**Process:**
- Continuous deployment for low-risk services
- SLO-based deployment gates for critical services
- Automated incident response for common failure modes
- Regular value stream mapping reviews to identify new bottlenecks

**Technology:**
- Full observability stack with metrics, logs, and traces correlated
- Automated canary analysis with machine learning anomaly detection
- Chaos engineering practices for resilience validation
- Self-service data platform for development and testing

### Step 6: Risk Mitigation

- **Regulatory risk**: Engage compliance early, demonstrate that automated pipelines provide better audit trails than manual processes
- **Resistance risk**: Start with volunteers, demonstrate measurable improvements, celebrate wins publicly
- **Skill gap risk**: Invest in training, pair experienced engineers with learners, provide dedicated learning time
- **Legacy system risk**: Do not attempt to modernise everything simultaneously; focus on new services first and gradually strangle legacy systems

### Step 7: Success Criteria

At the end of 18 months, the organisation should demonstrate:

- Lead time under 1 week for 80% of teams
- Deployment frequency of at least weekly for all teams
- Change failure rate below 10%
- MTTR under 1 hour for critical services
- Improved developer satisfaction scores (measured through surveys)
- Automated compliance evidence generation for audit requirements
