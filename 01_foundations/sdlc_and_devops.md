# SDLC and DevOps

## Overview

Understanding how DevOps integrates with the Software Development Lifecycle (SDLC) is fundamental to interview success. This file covers how DevOps practices transform each phase of the SDLC, from planning through to operations and feedback.

---

### Q1. How does DevOps transform the traditional SDLC?

**Answer:**

The traditional SDLC follows a linear, sequential progression through requirements, design, implementation, testing, deployment, and maintenance. DevOps transforms this model by introducing automation, feedback loops, and collaboration at every stage, converting a linear process into a continuous cycle.

In the planning phase, DevOps introduces practices like value stream mapping to identify bottlenecks and waste. Rather than lengthy requirements documents, teams use user stories and acceptance criteria that can be translated directly into automated tests. Planning tools are integrated with development and operations tooling to provide end-to-end visibility.

In the development phase, developers work with infrastructure as code alongside application code, ensuring that the application and its environment evolve together. Feature flags allow incomplete features to be merged to the main branch without exposing them to users, enabling continuous integration without sacrificing stability.

The testing phase is distributed across the entire pipeline rather than concentrated in a single phase. Unit tests run during development, integration tests run during CI, performance tests run in staging, and synthetic monitoring tests run in production. This shift-left approach catches defects earlier and reduces the cost of fixing them.

The deployment phase is automated through CI/CD pipelines. Manual deployment steps are replaced with scripted, repeatable processes. Deployment strategies like blue-green, canary, and rolling updates reduce risk and enable rapid rollback.

The operations phase is integrated with development through shared monitoring, on-call responsibilities, and incident management. Production telemetry feeds back into planning, closing the loop and creating a truly continuous lifecycle. This transformation converts the SDLC from a waterfall to an infinite loop of continuous improvement.

---

### Q2. What is the role of version control in DevOps?

**Answer:**

Version control, primarily Git in modern practice, serves as the foundation of nearly every DevOps practice. It is far more than a tool for managing source code; it is the single source of truth for the entire delivery pipeline.

For application code, version control enables continuous integration by providing a shared repository where developers integrate their work frequently. Branching strategies like trunk-based development or GitFlow define how teams coordinate their work. Pull request workflows enable code review, which is both a quality practice and a knowledge-sharing mechanism.

For infrastructure as code, version control provides the same benefits: history, auditability, collaboration, and rollback capability. When Terraform configurations, Kubernetes manifests, and Ansible playbooks are stored in Git, every infrastructure change has a clear author, reviewer, and rationale. GitOps takes this further by making Git the operational mechanism for deploying infrastructure changes.

For pipeline definitions, tools like GitHub Actions, GitLab CI, and Jenkins Pipeline store pipeline configurations as code in the repository. This means the build and deployment process is versioned alongside the code it operates on, ensuring consistency and reproducibility.

For documentation, storing docs alongside code ensures they are reviewed and updated as part of the development process. This addresses the chronic problem of documentation falling out of date.

For configuration, application configuration, feature flags, and environment-specific settings can be managed through version control, providing a complete audit trail of configuration changes.

The key principle is that anything that affects the behaviour of a system should be stored in version control. This includes not just source code but also infrastructure definitions, pipeline configurations, database migrations, monitoring rules, and alert definitions. This approach provides reproducibility, auditability, and collaboration for every aspect of the system.

---

### Q3. What is trunk-based development and how does it relate to DevOps?

**Answer:**

Trunk-based development (TBD) is a branching strategy where all developers integrate their work into a single shared branch (the "trunk," typically called main or master) at least once per day. Short-lived feature branches are permitted but should be merged within one to two days. This is in contrast to strategies like GitFlow, where long-lived feature branches and release branches can exist for weeks or months.

TBD is closely aligned with DevOps principles because it directly supports continuous integration. When all developers integrate frequently to a single branch, integration issues are detected quickly, the codebase is always in a known state, and the trunk is always a candidate for release. Long-lived branches, by contrast, accumulate merge conflicts, delay integration feedback, and make it difficult to maintain a releasable codebase.

The practice requires several supporting techniques. Feature flags allow incomplete or experimental features to be merged to trunk without being exposed to users in production. This decouples deployment (shipping code to production) from release (enabling a feature for users). Comprehensive automated testing is essential because every commit to trunk is a candidate for production deployment. Code review through short-lived pull requests ensures quality without creating bottlenecks.

Trunk-based development also simplifies CI/CD pipelines. With a single branch as the source of truth, the pipeline does not need complex logic to handle multiple long-lived branches with different configurations and merge strategies.

Research from the DORA team consistently shows that trunk-based development correlates with higher software delivery performance. Teams that practise TBD deploy more frequently, have shorter lead times, and recover from failures faster. In interviews, being able to discuss TBD and its trade-offs with other branching strategies demonstrates practical understanding of CI/CD practices.

---

### Q4. How do feature flags support DevOps practices?

**Answer:**

Feature flags (also called feature toggles) are a technique for modifying system behaviour without changing code. A feature flag is a conditional statement in code that checks a configuration value to determine whether a feature is enabled or disabled. This seemingly simple mechanism has profound implications for DevOps practices.

Feature flags enable **continuous deployment** by decoupling deployment from release. Developers can merge incomplete features to the main branch and deploy them to production behind a disabled flag. This supports trunk-based development and avoids the risks of long-lived feature branches. When the feature is ready, it can be enabled through a configuration change without a code deployment.

Feature flags enable **progressive delivery** through techniques like percentage rollouts, where a feature is enabled for a small percentage of users and gradually increased. This provides production feedback on new features with limited blast radius. If problems are detected, the flag can be disabled immediately without a rollback deployment.

Feature flags support **A/B testing** by enabling different feature variants for different user segments. Product teams can measure the impact of changes with statistical rigour before committing to a full rollout.

Feature flags facilitate **operational control** through kill switches that can disable expensive or problematic features during incidents. For example, a recommendation engine that depends on a degraded downstream service can be disabled to reduce load while the dependency is restored.

However, feature flags introduce complexity that must be managed. Stale flags (flags that are no longer needed) accumulate as technical debt and make the codebase harder to understand. A flag management process should include lifecycle tracking, regular cleanup of expired flags, and clear ownership. Tools like LaunchDarkly, Unleash, and Flagsmith provide management capabilities including audit logs, gradual rollouts, and user targeting.

---

### Q5. What is the role of automated testing in the DevOps pipeline?

**Answer:**

Automated testing is the backbone of confidence in a DevOps pipeline. Without comprehensive automated tests, teams cannot deploy frequently because each deployment carries unquantified risk. The testing strategy in a DevOps pipeline typically follows the test pyramid model, with different types of tests at different stages.

**Unit tests** form the base of the pyramid. They are fast, numerous, and test individual functions or methods in isolation. A healthy codebase might have thousands of unit tests that execute in seconds. They run on every commit and provide immediate feedback to developers.

**Integration tests** verify that components work together correctly. They test interactions between services, databases, APIs, and external dependencies. Integration tests are slower than unit tests and typically run after the build stage in the CI pipeline.

**End-to-end (E2E) tests** validate complete user workflows through the entire system. They are the slowest and most brittle tests, so they should be used sparingly for critical user journeys. Tools like Cypress, Playwright, and Selenium enable browser-based E2E testing.

**Contract tests** verify that the interfaces between services conform to agreed-upon contracts. Tools like Pact enable consumer-driven contract testing, where the consumer of an API defines the expected interface and the provider validates against it. This is particularly valuable in microservices architectures.

**Performance tests** validate that the system meets latency, throughput, and resource utilisation requirements under expected and peak load. Tools like k6, Gatling, and JMeter simulate load and measure system behaviour. Performance tests typically run against staging environments.

**Security tests** include SAST (scanning source code for vulnerabilities), DAST (testing running applications for vulnerabilities), and dependency scanning (checking for known vulnerabilities in third-party libraries). These tests are integrated into the CI/CD pipeline to catch security issues before production.

The key principle is that automated tests should provide fast, reliable feedback. Flaky tests (tests that pass or fail intermittently without code changes) undermine confidence and should be fixed or quarantined immediately. The test suite should be treated as a production system that requires the same attention to quality and maintenance as the application code.

---

### Q6. What is the difference between blue-green and canary deployments?

**Answer:**

Blue-green and canary deployments are both strategies for reducing the risk of production deployments, but they work differently and have different trade-offs.

**Blue-green deployment** maintains two identical production environments: blue (current) and green (new). The new version of the application is deployed to the green environment while the blue environment continues serving traffic. After the green environment is validated through smoke tests and health checks, traffic is switched from blue to green, typically through a load balancer or DNS change. If problems are detected, traffic can be switched back to blue immediately.

The advantages of blue-green deployment are simplicity and fast rollback. The entire traffic switch happens at once, so there is no period where users are split between versions. Rollback is equally simple: switch traffic back to blue. The disadvantage is cost: maintaining two complete production environments doubles infrastructure costs during the deployment window. There can also be complications with database migrations, since both environments must be compatible with the database schema.

**Canary deployment** routes a small percentage of traffic to the new version while the majority continues to use the current version. The percentage is gradually increased as confidence grows, typically monitored through automated metrics analysis. If error rates, latency, or other health indicators degrade, the canary is automatically rolled back.

The advantages of canary deployment are lower infrastructure cost (only a small additional capacity is needed for the canary) and real-world validation with production traffic. The disadvantage is complexity: the system must support routing a portion of traffic to a different version, and automated analysis must reliably detect problems. There is also a period where users are served by different versions, which can complicate debugging and create inconsistent user experiences.

| Aspect | Blue-Green | Canary |
|---|---|---|
| Traffic split | All-or-nothing | Gradual |
| Rollback speed | Instant | Fast |
| Infrastructure cost | Higher (2x) | Lower |
| Complexity | Lower | Higher |
| Real-world validation | Limited | Strong |

In practice, many organisations use canary deployments as the default strategy and reserve blue-green for major infrastructure changes. Kubernetes natively supports both strategies through services, and tools like Argo Rollouts and Flagger provide automated canary analysis.

---

### Q7. What is GitOps and how does it relate to the SDLC?

**Answer:**

GitOps is an operational framework that applies DevOps best practices for application development (version control, collaboration, CI/CD) to infrastructure and operations. The core principle is that Git is the single source of truth for the desired state of both infrastructure and applications. Changes are made through Git commits, and an automated reconciliation process ensures that the actual state of the system matches the desired state in Git.

GitOps relates to the SDLC by providing a unified workflow for both application and infrastructure changes. A developer making a code change and an operator updating a Kubernetes resource limit both follow the same process: create a branch, make the change, open a pull request, get it reviewed, and merge. The GitOps operator (such as ArgoCD or Flux) detects the merge and applies the changes to the target environment.

The GitOps model has two approaches to reconciliation. **Push-based GitOps** uses CI/CD pipelines that trigger on Git events and push changes to the target environment. **Pull-based GitOps** uses agents running in the target environment that continuously poll the Git repository and pull changes when they detect drift. Pull-based is generally preferred for Kubernetes environments because it does not require exposing cluster credentials to the CI system.

Key benefits of GitOps include complete audit trails (every change is a Git commit), easy rollback (revert the Git commit), disaster recovery (recreate the environment from Git), and consistency (the same desired state is applied regardless of who made the change).

GitOps integrates with the SDLC by providing the deployment and operations phases with the same rigour that version control provides to the development phase. Code review for infrastructure changes, automated testing of configuration changes, and version-controlled operational procedures all follow naturally from the GitOps model.

---

### Q8. How does DevOps handle database changes in the SDLC?

**Answer:**

Database changes are one of the most challenging aspects of DevOps and continuous delivery because databases are stateful and their changes are often irreversible. A dropped column cannot be restored from a Git revert in the same way that a code change can. DevOps addresses this through database migration practices and evolutionary database design.

**Migration-based approaches** use versioned migration scripts that are applied in sequence to evolve the database schema. Tools like Flyway, Liquibase, and Alembic manage migration versioning and ensure that each migration is applied exactly once. Migrations are stored in version control alongside application code and are applied as part of the CI/CD pipeline.

**Backward-compatible migrations** are essential for zero-downtime deployments. When the application and database are updated simultaneously, there is always a period where the old application version and the new database schema coexist (or vice versa). Migrations must be designed to be compatible with both the old and new application versions. This is achieved through the expand-and-contract pattern: first add new columns or tables (expand), then update the application to use the new schema, then remove the old columns or tables (contract).

**Blue-green database deployments** use two database schemas or databases. The new schema is prepared alongside the old one, and the application switches to the new schema as part of the deployment. This approach provides fast rollback but requires careful data synchronisation.

**Feature-flagged schema changes** combine feature flags with database migrations. The new schema is deployed and both old and new code paths exist simultaneously. The feature flag controls which code path is active, allowing gradual migration of traffic to the new schema.

Testing database migrations is critical. Migrations should be tested against a copy of the production database (or a representative subset) before being applied to production. Automated tests should verify both the forward migration and the rollback migration. Some organisations maintain a "migration test" stage in their CI/CD pipeline that applies and rolls back migrations against a test database.

---

### Q9. What is the role of environment management in DevOps?

**Answer:**

Environment management is the practice of creating, configuring, and maintaining the computing environments (development, testing, staging, production) used throughout the SDLC. Effective environment management is essential for DevOps because inconsistencies between environments are a major source of deployment failures.

The traditional approach to environment management involved manually configured, long-lived environments that gradually diverged from each other. Developers worked on their local machines with different operating systems and tool versions. Test environments were shared among multiple teams and were frequently in an unknown state. Staging environments were supposed to mirror production but often did not, due to configuration drift and budget constraints.

DevOps transforms environment management through several practices. **Infrastructure as code** ensures that environments are defined in machine-readable files that can be versioned, reviewed, and applied consistently. The same Terraform or CloudFormation templates can create identical environments across development, staging, and production.

**Containerisation** provides environment consistency at the application level. Docker containers package the application with its dependencies, ensuring that the same container image runs identically across environments. This eliminates the "works on my machine" problem for application-level dependencies.

**Ephemeral environments** are created on demand and destroyed after use. Rather than maintaining long-lived shared test environments, teams spin up a fresh environment for each feature branch or test run. This eliminates contention between teams and ensures a clean starting state. Tools like Terraform, Kubernetes namespaces, and cloud APIs make ephemeral environments practical.

**Self-service provisioning** allows developers to create and manage their own environments without filing tickets with an operations team. A platform team provides templates, pipelines, and guardrails, and developers use a self-service portal or CLI to instantiate environments within defined parameters.

**Environment parity** means keeping all environments as similar to production as possible. Differences in operating systems, dependency versions, network configuration, and data can all cause issues that appear only in production. While perfect parity is often impractical (production databases are too large for development, for example), teams should minimise differences and document those that exist.

---

### Q10. How does observability integrate into the DevOps SDLC?

**Answer:**

Observability is the ability to understand the internal state of a system by examining its external outputs. In the DevOps SDLC, observability is not an afterthought bolted on during the operations phase; it is integrated throughout the entire lifecycle from design through production.

During the **design phase**, teams plan their observability strategy alongside their feature design. This includes identifying key metrics (request latency, error rate, throughput), defining SLOs (Service Level Objectives), and designing structured logging and distributed tracing into the application architecture. Observability requirements should be part of the definition of done for any feature.

During the **development phase**, developers instrument their code with metrics, logs, and traces. Libraries like Prometheus client libraries, OpenTelemetry SDKs, and structured logging frameworks are used to emit telemetry from the application code. Developers can test their observability instrumentation locally using tools like Prometheus, Grafana, and Jaeger running in Docker containers.

During the **testing phase**, observability data from test runs provides additional validation beyond pass/fail assertions. Performance test results are captured as metrics and compared against baselines. Integration test failures are correlated with logs and traces to accelerate debugging.

During the **deployment phase**, observability data drives deployment decisions. Canary deployments use real-time metrics to determine whether the new version is healthy. Automated rollback mechanisms trigger when observability signals indicate degradation.

During the **operations phase**, observability enables proactive incident detection, rapid diagnosis, and data-driven capacity planning. Dashboards provide real-time system health visibility. Alerting rules notify on-call engineers of anomalies. Distributed traces allow engineers to follow a request through multiple services to identify the source of latency or errors.

The feedback loop from operations observability back to planning completes the cycle. Production metrics inform capacity planning. Error patterns inform reliability investment decisions. User behaviour data informs feature prioritisation. This continuous feedback loop is one of the defining characteristics of a mature DevOps practice.
