# Continuous Delivery and Deployment

## Overview

Continuous delivery and continuous deployment extend CI by automating the release process. This file covers the strategies, patterns, and tools that enable organisations to deploy software safely and frequently.

---

### Q1. What is the difference between continuous delivery and continuous deployment?

**Answer:**

Continuous delivery (CD) is the practice of ensuring that software is always in a releasable state. Every change that passes the automated pipeline could be deployed to production at any time. However, the actual deployment to production requires a manual decision, typically a human clicking a button or approving a release. The key value proposition is that deployment becomes a business decision rather than a technical event.

Continuous deployment extends this by removing the manual gate entirely. Every change that passes all automated checks is automatically deployed to production without human intervention. This requires extremely high confidence in the automated test suite and typically incorporates progressive delivery techniques to limit the blast radius of problematic changes.

The distinction matters because different organisational contexts favour different approaches. Continuous delivery is appropriate for organisations with regulatory requirements for manual approval, products with complex release coordination (multi-component systems that must be released together), or teams that are building confidence in their automation. Continuous deployment is appropriate for organisations with mature test automation, services that can be independently deployed, and cultures that embrace frequent small releases.

Both approaches share the fundamental requirement that the pipeline must be able to produce a deployable artefact from any commit on the main branch. The difference is solely in who or what makes the final deployment decision. In practice, many organisations start with continuous delivery and evolve toward continuous deployment as their confidence and tooling mature.

---

### Q2. What are deployment strategies and when would you use each?

**Answer:**

Deployment strategies determine how new versions of software are rolled out to production. Each strategy offers different trade-offs between risk, complexity, resource requirements, and rollback speed.

**Rolling deployment** gradually replaces instances of the old version with the new version. At any given time, both versions are serving traffic. This is the default strategy in Kubernetes Deployments. It requires minimal additional infrastructure but means that during the rollout, users may be served by different versions.

**Blue-green deployment** maintains two identical environments. Traffic is switched entirely from the old (blue) to the new (green) after validation. Rollback is instant by switching traffic back. The cost is maintaining two full environments. Database compatibility between versions must be managed carefully.

**Canary deployment** routes a small percentage of traffic to the new version and gradually increases it. This provides real-world validation with limited exposure. Automated canary analysis tools compare error rates, latency, and other metrics between the canary and the baseline. If degradation is detected, the canary is rolled back automatically.

**A/B deployment** is similar to canary but routes traffic based on user attributes rather than random percentage. This enables testing specific user segments and measuring business metrics alongside technical metrics.

**Feature flag deployment** deploys the new code to all users but controls activation through configuration. The deployment itself is risk-free because the new code is dormant. The risk is in enabling the flag. This strategy provides the finest-grained control and enables instant rollback (disable the flag).

| Strategy | Risk | Complexity | Rollback Speed | Cost |
|---|---|---|---|---|
| Rolling | Medium | Low | Slow (redeploy) | Low |
| Blue-green | Low | Medium | Instant | High (2x infra) |
| Canary | Low | High | Fast | Medium |
| Feature flag | Very low | Medium | Instant | Low |

The choice depends on context. A stateless API might use canary deployments. A database migration might use blue-green. A UI change might use feature flags. Many organisations use different strategies for different types of changes.

---

### Q3. How do you design a CD pipeline for a production service?

**Answer:**

A production CD pipeline automates the journey from a merged pull request to a running production deployment with appropriate safety checks at each stage.

```
Merge to Main --> Build --> Unit Tests --> Integration Tests -->
  Security Scan --> Artefact Publish --> Deploy to Staging -->
  Staging Tests --> Manual Approval (optional) --> Canary Deploy -->
  Automated Analysis --> Full Rollout --> Post-deploy Verification
```

**Build and test stage**: Compile the application, run unit tests, run integration tests, perform static analysis, and scan for security vulnerabilities. This stage should complete in under 10 minutes. The output is a versioned, immutable artefact (typically a Docker image tagged with the Git SHA).

**Artefact promotion**: The built artefact is pushed to a container registry. The same image will be used across all environments. Environment-specific configuration is injected at deployment time, not build time.

**Staging deployment**: The artefact is deployed to a staging environment that mirrors production as closely as possible. Automated smoke tests and integration tests run against the staging deployment. This catches environment-specific issues that unit tests miss.

**Production deployment**: Using a canary or blue-green strategy, the artefact is deployed to production. Automated health checks verify that the new version starts successfully. For canary deployments, a small percentage of traffic is routed to the new version.

```yaml
# ArgoCD Rollout with canary strategy
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: my-service
spec:
  strategy:
    canary:
      steps:
        - setWeight: 5
        - pause: { duration: 5m }
        - setWeight: 25
        - pause: { duration: 10m }
        - setWeight: 50
        - pause: { duration: 10m }
        - setWeight: 100
      canaryMetrics:
        - name: error-rate
          successCondition: result < 0.01
```

**Post-deploy verification**: After full rollout, automated synthetic tests verify critical user journeys. Monitoring dashboards and alerts are checked for anomalies. If issues are detected within the bake time (typically 15-60 minutes), the deployment is rolled back.

**Rollback mechanism**: The pipeline must support automated and manual rollback. For container-based deployments, rollback means deploying the previous container image. For database changes, rollback requires forward-compatible migrations.

---

### Q4. How do you implement rollback strategies?

**Answer:**

Rollback is the process of reverting a production deployment to a previous known-good state. Effective rollback strategies are essential because even with comprehensive testing, some issues only manifest in production. The goal is to minimise the time between detecting a problem and restoring service.

**Artefact-based rollback** is the simplest and most reliable approach. Since the CI pipeline produces immutable artefacts (Docker images), rolling back means deploying the previous version's artefact. In Kubernetes, this is as simple as updating the image tag in the deployment manifest. ArgoCD and similar tools maintain deployment history and support one-click rollback.

```bash
# Kubernetes rollback to previous revision
kubectl rollout undo deployment/my-service

# ArgoCD rollback to specific revision
argocd app rollout undo my-service --revision 42
```

**Database rollback** is more complex because database changes are stateful. The expand-and-contract pattern ensures that the current and previous application versions are always compatible with the database schema. This means that rolling back the application does not require rolling back the database. For cases where database rollback is necessary, migration tools like Flyway provide undo migrations, but these must be tested and verified in advance.

**Feature flag rollback** disables a problematic feature without changing the deployed code. This is the fastest rollback mechanism (seconds rather than minutes) and does not require a deployment pipeline run. However, it requires that the feature was deployed behind a flag.

**Traffic-based rollback** in blue-green deployments switches traffic back to the previous environment. In canary deployments, the canary weight is set to zero. Both approaches provide fast rollback without a new deployment.

**Automated rollback** triggers rollback based on observability signals. If error rates exceed a threshold, latency degrades beyond an SLO, or health checks fail, the deployment is automatically rolled back. Tools like Argo Rollouts, Flagger, and Spinnaker support automated rollback based on metrics from Prometheus, Datadog, or New Relic.

The key principle is that rollback should be practiced regularly, not just theorised. Teams should test their rollback procedures during normal operations (not during incidents) to verify they work correctly and to build muscle memory.

---

### Q5. What is progressive delivery?

**Answer:**

Progressive delivery is an approach to software releases that builds on continuous delivery by adding fine-grained control over which users receive new features and when. It encompasses canary releases, feature flags, A/B testing, and dark launches as complementary techniques for reducing deployment risk.

The core idea is that deploying code to production and releasing a feature to users are separate concerns that should be managed independently. A feature can be deployed to all production servers but released to no users (behind a disabled flag), a subset of users (canary or percentage rollout), or specific user segments (beta testers, internal users, users in a specific region).

**Canary releases** expose a new version to a small percentage of traffic and gradually increase exposure based on automated health checks. If metrics degrade, the rollout is halted and rolled back. This provides real-world validation with limited blast radius.

**Ring-based deployments** deploy to progressively larger groups. Ring 0 might be the development team, Ring 1 internal employees, Ring 2 beta users, and Ring 3 all users. This approach, used extensively by Microsoft, allows human feedback at each ring before expanding.

**Dark launches** deploy new functionality to production but route it through a shadow path that does not affect real users. The new code processes real production traffic in parallel with the existing code, and the results are compared. This validates performance and correctness under real-world load without user impact.

**Experimentation platforms** extend progressive delivery with statistical rigour. A/B tests measure the impact of changes on business metrics (conversion rate, engagement, revenue) with statistical significance. This enables data-driven decisions about whether to fully roll out a feature.

Progressive delivery requires supporting infrastructure: feature flag management systems, traffic routing capabilities, automated metrics analysis, and experimentation platforms. Tools like LaunchDarkly, Split.io, Argo Rollouts, and Flagger provide these capabilities. The investment pays off through reduced deployment risk and faster feedback on feature impact.

---

### Q6. How do you manage secrets in CD pipelines?

**Answer:**

Secrets management in CD pipelines is a critical security concern. Pipelines need access to credentials for deploying to cloud providers, pushing to container registries, accessing databases, and calling external APIs. These credentials must be managed securely without embedding them in code or pipeline definitions.

**External secrets managers** are the preferred approach. Tools like HashiCorp Vault, AWS Secrets Manager, Azure Key Vault, and Google Secret Manager provide centralised, audited, access-controlled storage for secrets. The CD pipeline authenticates to the secrets manager and retrieves secrets at runtime rather than storing them in pipeline configuration.

**CI/CD platform secrets** (GitHub Actions secrets, GitLab CI variables, Jenkins credentials) provide encrypted storage for pipeline credentials. These are convenient but should be limited to credentials needed for the pipeline itself (cloud provider access, registry credentials). Application secrets should be managed through a dedicated secrets manager.

**OIDC-based authentication** eliminates the need for long-lived credentials in pipelines. GitHub Actions and GitLab CI support OIDC tokens that can be exchanged for short-lived cloud provider credentials. This means the pipeline does not store any cloud credentials; it receives temporary credentials for each run.

```yaml
# GitHub Actions OIDC authentication with AWS
permissions:
  id-token: write
steps:
  - uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: arn:aws:iam::123456789012:role/deploy-role
      aws-region: eu-west-1
```

**Kubernetes secrets** in GitOps workflows require special handling because Kubernetes Secret manifests contain base64-encoded (not encrypted) values. Storing these in Git violates security principles. Solutions include Sealed Secrets (encrypts secrets so they can be stored in Git), External Secrets Operator (syncs secrets from external managers), and SOPS (encrypts secret values in YAML files).

**Secret rotation** should be automated. Long-lived credentials are a security risk. Secrets should be rotated regularly (typically every 90 days) and the rotation process should be automated to avoid service disruptions. Vault and cloud-native secrets managers support automatic rotation.

---

### Q7. What is a deployment pipeline as code?

**Answer:**

Deployment pipeline as code is the practice of defining the entire CI/CD pipeline in version-controlled configuration files rather than through a GUI or manual configuration. This brings the benefits of version control, code review, and reproducibility to the pipeline itself.

Every major CI/CD platform supports pipeline as code. GitHub Actions uses YAML files in `.github/workflows/`. GitLab CI uses `.gitlab-ci.yml`. Jenkins uses `Jenkinsfile` (Groovy). Azure DevOps uses `azure-pipelines.yml`. CircleCI uses `.circleci/config.yml`.

The advantages are significant. **Version control** means the pipeline definition evolves alongside the application code. When you check out a historical commit, you get the pipeline that was used to build that commit. **Code review** means pipeline changes go through the same review process as application changes, catching errors before they affect the build. **Reproducibility** means the pipeline can be recreated from scratch, which is important for disaster recovery and for setting up new projects.

```groovy
// Jenkinsfile example
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                sh 'make build'
            }
        }
        stage('Test') {
            parallel {
                stage('Unit Tests') {
                    steps { sh 'make test-unit' }
                }
                stage('Integration Tests') {
                    steps { sh 'make test-integration' }
                }
            }
        }
        stage('Deploy') {
            when { branch 'main' }
            steps {
                sh 'make deploy'
            }
        }
    }
}
```

**Pipeline templates and shared libraries** enable reuse across projects. Rather than each team writing their pipeline from scratch, a platform team can provide standardised templates that include security scanning, compliance checks, and deployment best practices. Teams extend the templates with project-specific configuration.

**Testing pipelines** is an emerging practice. Pipeline changes can be tested in a sandbox environment before being merged to the main branch. Some organisations maintain a "pipeline-as-code test suite" that validates pipeline syntax and behaviour.

---

### Q8. How do you handle multi-environment deployments?

**Answer:**

Multi-environment deployments involve promoting an application through a series of environments (development, staging, production) with appropriate validation at each stage. The challenge is managing environment-specific configuration while ensuring that the deployed artefact is identical across environments.

**Environment parity** is the foundational principle. Environments should be as similar as possible in infrastructure, configuration, and data. Differences between environments are a common source of "works in staging but not in production" failures. Infrastructure as code ensures that environments are provisioned from the same templates, with only environment-specific parameters varying.

**Configuration management** separates environment-specific values from the application artefact. The application is built once and deployed to all environments. Configuration values (database URLs, API endpoints, feature flags, resource limits) are injected at deployment time through environment variables, ConfigMaps (Kubernetes), parameter stores (AWS SSM), or configuration files.

```yaml
# Kubernetes ConfigMap per environment
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: staging
data:
  DATABASE_URL: "postgres://staging-db:5432/myapp"
  LOG_LEVEL: "debug"
  FEATURE_NEW_UI: "true"
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: production
data:
  DATABASE_URL: "postgres://prod-db:5432/myapp"
  LOG_LEVEL: "info"
  FEATURE_NEW_UI: "false"
```

**Promotion workflows** define how artefacts move between environments. A typical workflow promotes an artefact from development to staging after CI passes, from staging to production after staging tests pass and optional manual approval is granted. GitOps tools like ArgoCD can manage promotion by updating the image tag in the environment-specific directory of a Git repository.

**Environment provisioning** should be automated and on-demand. Ephemeral environments that are created for each feature branch and destroyed after merge provide isolated testing without resource contention. Tools like Terraform, Kubernetes namespaces, and cloud APIs make ephemeral environments practical.

**Data management** across environments is a challenge. Production databases contain real user data that cannot be copied to development environments for privacy and compliance reasons. Solutions include synthetic data generation, anonymised production data snapshots, and data subsetting tools that create representative but small datasets.

---

### Q9. What is ArgoCD and how does it enable continuous deployment?

**Answer:**

ArgoCD is a declarative, GitOps-based continuous delivery tool for Kubernetes. It continuously monitors a Git repository containing Kubernetes manifests and automatically synchronises the desired state in Git with the actual state in the Kubernetes cluster. ArgoCD is one of the most widely adopted GitOps tools and is a CNCF graduated project.

The core workflow is straightforward. Application manifests (Kubernetes YAML, Helm charts, or Kustomize overlays) are stored in a Git repository. ArgoCD watches this repository and detects when the desired state in Git differs from the actual state in the cluster. It then synchronises the cluster to match Git, either automatically or with manual approval.

```yaml
# ArgoCD Application definition
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-service
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/org/manifests.git
    targetRevision: main
    path: services/my-service/production
  destination:
    server: https://kubernetes.default.svc
    namespace: my-service
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

**Key features** include automatic drift detection (ArgoCD detects and optionally corrects manual changes to the cluster), multi-cluster support (manage deployments across multiple Kubernetes clusters from a single ArgoCD instance), SSO integration (authenticate through OIDC providers), RBAC (control who can sync which applications), and a web UI that visualises the application topology and sync status.

**ArgoCD with Argo Rollouts** provides advanced deployment strategies. Argo Rollouts extends Kubernetes with Rollout resources that support canary deployments with automated analysis, blue-green deployments, and traffic management integration with service meshes and ingress controllers.

**The deployment workflow** in an ArgoCD-based system is: developer merges code, CI pipeline builds and pushes a Docker image, CI updates the image tag in the manifests repository, ArgoCD detects the change and syncs the cluster. This separation of concerns between CI (building artefacts) and CD (deploying artefacts) is a key GitOps principle.

---

### Q10. How do you test and validate CD pipelines?

**Answer:**

CD pipelines are critical infrastructure that require their own testing and validation practices. A broken pipeline can block all deployments, and a misconfigured pipeline can deploy incorrect or insecure artefacts.

**Pipeline linting** catches syntax errors before pipeline changes are merged. GitHub Actions has `actionlint`, GitLab CI has `gitlab-ci-lint`, and Jenkins has pipeline syntax validation. These tools can run locally and in CI to validate pipeline definitions.

**Dry-run testing** executes pipeline logic without performing actual deployments. Terraform's `plan` command shows what would change without applying changes. Kubernetes `kubectl diff` shows manifest differences without applying them. Helm `template` renders charts without installing them.

**Staging pipeline testing** uses a non-production environment to validate pipeline changes. Before merging a pipeline change to the main branch, test it against a staging environment. Some CI platforms support this through workflow dispatch or branch-specific pipeline overrides.

**Pipeline monitoring** tracks pipeline health metrics: success rate, duration, failure reasons, and queue time. Dashboards showing these metrics help identify degradation trends before they become critical. Alerts on pipeline failure rate and duration regressions provide early warning.

**Chaos testing** for pipelines intentionally introduces failures to verify that error handling and rollback mechanisms work correctly. Simulate a failed health check to verify automatic rollback. Simulate a registry outage to verify graceful failure. Simulate a timeout to verify that the pipeline does not leave resources in a partially deployed state.

**Access control** ensures that pipeline definitions cannot be modified without appropriate review. Branch protection rules should require pull request reviews for changes to pipeline files. The pipeline execution environment should have the minimum necessary permissions (principle of least privilege).

**Audit logging** records every pipeline execution, including who triggered it, what parameters were used, what artefacts were produced, and what was deployed. This is essential for compliance and incident investigation.
