# Problem 02: Team Structure Design

## Problem Statement

A growing e-commerce company has 12 development teams and a centralised operations team of 8 engineers. The operations team is a bottleneck: they manage all deployments, infrastructure provisioning, and incident response. Deployment requests queue for an average of 3 days. Incident response is slow because operators lack context about application behaviour, and developers lack access to production systems.

Design a new team structure that eliminates the operations bottleneck while maintaining operational standards and reliability.

---

## Worked Solution

### Step 1: Analyse the Current Structure and Pain Points

The current structure follows a traditional model where operations is a shared service:

```
12 Dev Teams --> Deployment Queue --> Ops Team (8 engineers) --> Production
```

Key problems:
- Operations team is a single point of bottleneck for 12 teams
- Context switching: ops engineers must understand 12+ different applications
- Knowledge silos: developers lack operational knowledge, operators lack application knowledge
- Misaligned incentives: developers are measured on feature delivery, operators on stability

### Step 2: Define the Target Structure Using Team Topologies

Apply the Team Topologies framework to design a structure with four team types:

**Stream-aligned teams** (the 12 development teams, restructured): Each team owns one or more services end-to-end, from development through production operations. Teams include embedded operational capability.

**Platform team** (new, formed from the operations team): Builds and maintains shared infrastructure, CI/CD pipelines, monitoring, and developer tools as a self-service platform.

**Enabling team** (temporary): Coaches stream-aligned teams on operational practices during the transition period.

**Complicated subsystem team** (if needed): Owns specialised infrastructure components like databases or networking that require deep expertise.

### Step 3: Design the Platform Team

Transform 5 of the 8 operations engineers into a platform team:

```
Platform Team (5 engineers)
├── CI/CD Pipeline Platform (shared pipelines, build systems)
├── Infrastructure Platform (Terraform modules, Kubernetes clusters)
├── Observability Platform (Prometheus, Grafana, logging, tracing)
└── Developer Portal (self-service provisioning, documentation)
```

The platform team operates as an internal product team:
- Treats the 12 stream-aligned teams as customers
- Maintains a product roadmap based on developer needs
- Provides self-service interfaces (CLI tools, web portals, API)
- Publishes golden paths (recommended, well-supported configurations)
- Measures success through platform adoption and developer satisfaction

### Step 4: Design the Enabling Team

The remaining 3 operations engineers form a temporary enabling team:

- Rotate through stream-aligned teams over 6-9 months
- Teach operational practices: monitoring, incident response, on-call
- Help teams build their first CI/CD pipelines and IaC configurations
- Create training materials and runbook templates
- Once all teams are self-sufficient, enabling team members join stream-aligned teams or the platform team

### Step 5: Restructure Stream-Aligned Teams

Each of the 12 stream-aligned teams should have:

- 6-8 engineers (respecting the two-pizza team principle)
- Full-stack capability including infrastructure
- Ownership of their CI/CD pipeline (built on the platform team's foundations)
- Ownership of their monitoring and alerting
- On-call rotation for their services
- Authority to deploy to production independently

Not every team member needs to be an infrastructure expert. The team should have at least one member with strong operational skills, and all members should have basic operational literacy (reading dashboards, responding to alerts, following runbooks).

### Step 6: Define Interaction Modes

Using Team Topologies interaction modes:

| Team A | Team B | Interaction Mode |
|---|---|---|
| Stream-aligned | Platform | X-as-a-Service |
| Stream-aligned | Enabling | Facilitating |
| Stream-aligned | Stream-aligned | Collaboration (when needed) |
| Platform | Enabling | Collaboration |

The X-as-a-Service interaction between stream-aligned and platform teams is critical. The platform team provides well-documented, self-service tools and infrastructure. Stream-aligned teams consume these services without needing to understand the underlying implementation. This reduces cognitive load on stream-aligned teams while maintaining standardisation.

### Step 7: Implement Guardrails

Self-service does not mean uncontrolled. Implement guardrails to maintain standards:

- **Pipeline templates**: Platform team provides standardised pipeline templates that include security scanning, testing, and compliance checks
- **Infrastructure modules**: Approved Terraform modules for common infrastructure patterns (load-balanced web service, background worker, database)
- **Policy-as-code**: OPA policies that automatically reject non-compliant infrastructure changes
- **Cost controls**: Budget alerts and resource quotas per team
- **Security baselines**: Container image scanning, network policies, RBAC

### Step 8: Transition Plan

**Weeks 1-4**: Form the platform and enabling teams. Platform team begins building self-service tooling. Enabling team begins working with the first 3 stream-aligned teams.

**Months 2-3**: First 3 teams achieve self-service deployment capability. Enabling team moves to the next 3 teams.

**Months 4-6**: 6 teams operating independently. Platform team iterates on tooling based on feedback. Enabling team moves to remaining teams.

**Months 7-9**: All 12 teams operating independently. Enabling team dissolves. Platform team continues improving the platform.

### Step 9: Measure Success

- Deployment queue wait time: from 3 days to 0 (self-service)
- Deployment frequency: per-team improvement tracked individually
- Incident MTTR: should decrease as teams have direct application context
- Developer satisfaction: measured through quarterly surveys
- Platform adoption: percentage of teams using platform services
- Operational incidents caused by lack of expertise: should decrease over time
