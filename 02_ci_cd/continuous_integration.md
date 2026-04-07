# Continuous Integration

## Overview

Continuous Integration (CI) is the practice of frequently integrating code changes into a shared repository, with each integration verified by automated builds and tests. This file covers CI concepts, tools, and best practices for interview preparation.

---

### Q1. What are the key principles of continuous integration?

**Answer:**

Continuous integration is built on several foundational principles that work together to provide fast, reliable feedback on code changes.

**Frequent integration** is the most fundamental principle. Developers should integrate their work into the shared mainline at least once per day, ideally multiple times. Frequent integration keeps changes small, reduces merge conflicts, and ensures that integration issues are detected early. The longer code lives on a branch without integration, the greater the risk of conflicts and unexpected interactions.

**Automated build** means that the entire application can be built from source with a single command, without manual steps. The build process includes compiling code, resolving dependencies, running code generation, and producing deployable artefacts. Build automation eliminates "works on my machine" problems and ensures reproducibility.

**Automated testing** is triggered by every integration. The test suite should be comprehensive enough to catch regressions and fast enough to provide feedback within minutes. A CI build that takes 30 minutes or more discourages frequent integration. The test suite typically includes unit tests, integration tests, and static analysis.

**Fast feedback** means that developers learn about build or test failures within minutes of committing code. If the feedback loop is too slow, developers move on to other tasks and context-switch back to the failed commit later, which is inefficient. The target is CI feedback within 10 minutes.

**Fix broken builds immediately** is a cultural norm that the team's highest priority is restoring a broken build. A broken build blocks the entire team because no one can confidently integrate their work. Some teams use a "stop the line" approach borrowed from lean manufacturing, where all development pauses until the build is fixed.

**Everyone commits to the mainline** means there are no isolated branches that go days without integration. While short-lived feature branches (1-2 days) are acceptable, long-lived branches defeat the purpose of CI by deferring integration.

---

### Q2. How do you design a CI pipeline for a microservices architecture?

**Answer:**

Designing CI for microservices requires balancing the independence of individual services with the need for cross-service validation. The key decisions involve repository strategy, pipeline structure, and testing approach.

**Repository strategy** is the first decision. In a polyrepo approach, each service has its own repository and its own CI pipeline. This provides clear ownership and independent builds but complicates cross-service changes. In a monorepo approach, all services live in a single repository, and the CI system must detect which services were affected by a change and run only their pipelines. Tools like Bazel, Nx, and Turborepo provide monorepo build optimisation.

**Pipeline structure** for each service typically follows these stages:

```yaml
# Example GitHub Actions pipeline for a microservice
name: CI
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: make lint

  unit-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: make test-unit
      - uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage/

  integration-test:
    needs: [lint, unit-test]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: docker compose up -d
      - run: make test-integration
      - run: docker compose down

  build:
    needs: [integration-test]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: docker build -t myservice:${{ github.sha }} .
      - run: docker push registry.example.com/myservice:${{ github.sha }}
```

**Testing strategy** in microservices CI includes:
- Unit tests within each service (fast, run on every commit)
- Integration tests using Docker Compose or Testcontainers to spin up dependencies
- Contract tests using Pact or similar to verify API contracts between services
- End-to-end tests in a shared staging environment (run less frequently, typically on merge to main)

**Dependency management** between services requires contract testing. When Service A depends on Service B's API, a contract test verifies that Service B still satisfies Service A's expectations. This catches breaking changes without requiring both services to be built and deployed together.

The key principle is that each service's CI pipeline should provide high confidence that the service works correctly both in isolation and in conjunction with its dependencies, without requiring the entire system to be built for every change.

---

### Q3. How do you handle CI for a monorepo?

**Answer:**

Monorepo CI presents unique challenges because a single repository contains multiple projects, services, or packages. A naive approach of building and testing everything on every change is wasteful and slow. Effective monorepo CI uses change detection and caching to maintain fast feedback loops.

**Change detection** identifies which projects are affected by a given commit and builds only those projects. This is achieved through dependency graph analysis: if a commit modifies files in the `services/auth/` directory, only the auth service and its dependents need to be built. Tools that support this include Bazel (through its built-in dependency tracking), Nx (for JavaScript/TypeScript monorepos), Turborepo, and custom scripts using `git diff` to detect changed paths.

```bash
# Simple change detection using git diff
CHANGED_SERVICES=$(git diff --name-only HEAD~1 | grep "^services/" | cut -d/ -f2 | sort -u)
for service in $CHANGED_SERVICES; do
  echo "Building service: $service"
  make -C "services/$service" build test
done
```

**Build caching** stores the outputs of previous builds and reuses them when the inputs have not changed. Bazel provides hermetic builds with content-addressable caching. Nx and Turborepo provide similar caching for Node.js projects. Remote caches (shared across developer machines and CI) prevent redundant work across the team.

**Parallel execution** is essential for monorepo CI performance. Independent build tasks (linting service A, testing service B) should run in parallel. CI systems like GitHub Actions and GitLab CI support matrix strategies and parallel jobs. Build tools like Bazel automatically parallelise tasks based on the dependency graph.

**Shared libraries** in a monorepo require special attention. A change to a shared utility library might affect many services. The CI system must trace the dependency graph to identify all affected services and build/test them. Without this, a shared library change could introduce a regression that is not caught until deployment.

**CI performance at scale** requires attention to checkout times (shallow clones for large repos), test distribution (splitting test suites across multiple machines), and resource management (right-sizing CI runners). Some organisations use dedicated CI hardware or self-hosted runners for monorepo builds.

---

### Q4. What is the difference between GitHub Actions, GitLab CI, and Jenkins?

**Answer:**

These three CI/CD platforms represent different approaches to pipeline automation, each with distinct strengths and trade-offs.

**GitHub Actions** is a cloud-native CI/CD platform integrated directly into GitHub. Pipelines are defined in YAML files stored in `.github/workflows/`. Actions has a large marketplace of reusable actions contributed by the community. It supports both GitHub-hosted runners (managed infrastructure) and self-hosted runners. The event-driven model allows pipelines to trigger on a wide range of GitHub events beyond just code pushes.

| Strength | Limitation |
|---|---|
| Deep GitHub integration | Vendor lock-in to GitHub |
| Large marketplace of reusable actions | Limited debugging for complex workflows |
| Managed runners with zero setup | GitHub-hosted runner performance can vary |
| Matrix strategies for parallel testing | YAML syntax can become complex |

**GitLab CI** is integrated into the GitLab platform and defined in a `.gitlab-ci.yml` file at the repository root. It provides a comprehensive feature set including environments, review apps, container registries, and security scanning, all within a single platform. GitLab CI is particularly strong for organisations that use GitLab for the full DevOps lifecycle.

| Strength | Limitation |
|---|---|
| Full DevOps platform integration | Vendor lock-in to GitLab |
| Built-in container registry and security scanning | Self-managed GitLab requires infrastructure |
| Review apps for branch previews | Pipeline syntax less flexible than Jenkins |
| Parent-child and multi-project pipelines | Community smaller than GitHub Actions |

**Jenkins** is an open-source, self-hosted automation server with a massive plugin ecosystem. Pipelines are defined in Groovy-based Jenkinsfiles. Jenkins is highly customisable and can integrate with virtually any tool or platform. However, it requires significant operational effort to maintain.

| Strength | Limitation |
|---|---|
| Extremely flexible and customisable | Requires self-hosting and maintenance |
| Massive plugin ecosystem | Groovy pipelines can be complex |
| No vendor lock-in | UI is dated compared to competitors |
| Enterprise features (CloudBees) | Plugin compatibility issues |

For interviews, you should be able to discuss the trade-offs and recommend the appropriate tool based on context. A startup already on GitHub would benefit from GitHub Actions. An enterprise with existing GitLab infrastructure would benefit from GitLab CI. An organisation with complex, highly customised pipelines and dedicated platform engineers might prefer Jenkins.

---

### Q5. How do you optimise CI build times?

**Answer:**

Slow CI builds are one of the most common complaints in engineering organisations. When CI takes 30+ minutes, developers batch their commits, switch context while waiting, and lose the fast feedback loop that makes CI valuable. Several strategies address build performance.

**Caching** is the most impactful optimisation. Cache dependency downloads (npm packages, Maven artefacts, Python wheels) between builds. Cache compiled artefacts and intermediate build results. Most CI platforms provide native caching support.

```yaml
# GitHub Actions caching example
- uses: actions/cache@v4
  with:
    path: ~/.npm
    key: npm-${{ hashFiles('**/package-lock.json') }}
    restore-keys: npm-
```

**Parallelisation** splits work across multiple machines or jobs. Run linting, unit tests, and integration tests in parallel rather than sequentially. Split large test suites across multiple runners using test splitting tools.

```yaml
# Parallel test execution with GitHub Actions matrix
strategy:
  matrix:
    shard: [1, 2, 3, 4]
steps:
  - run: npx jest --shard=${{ matrix.shard }}/4
```

**Incremental builds** only rebuild and retest components affected by the change. In a monorepo, this means detecting which projects were modified. For individual projects, this means using build tools that support incremental compilation.

**Docker layer caching** significantly speeds up container builds. Order Dockerfile instructions from least to most frequently changed, so that dependency installation layers are cached and only application code layers are rebuilt.

**Selective testing** runs only the tests related to the changed code. Tools like Jest (with `--changedSince`) and pytest (with `pytest-incremental`) can identify and run only affected tests.

**Build infrastructure** improvements include using faster CI runners (larger instances with more CPU and RAM), using local SSDs for build workspaces, and locating CI runners in the same region as artifact registries and dependency mirrors.

**Measuring and monitoring** build times is essential for maintaining performance. Track p50 and p95 build times over time. Alert when build times exceed thresholds. Identify the slowest steps and optimise them. Some organisations publish build time leaderboards to create friendly competition between teams.

---

### Q6. What is a build artefact and how should artefacts be managed?

**Answer:**

A build artefact is the output of a CI build process: a compiled binary, a Docker image, a JAR file, a ZIP archive, or any other deployable package. Artefact management is critical because the same artefact should be promoted through environments (dev, staging, production) rather than being rebuilt at each stage. Rebuilding introduces the risk that the production build differs from what was tested.

**Artefact registries** store and distribute artefacts. Common registries include Docker Hub and Amazon ECR for container images, Nexus and Artifactory for Maven/npm/PyPI packages, and cloud-native registries like GitHub Packages and GitLab Package Registry. Registries provide versioning, access control, and vulnerability scanning.

**Versioning** of artefacts should be deterministic and traceable. Common strategies include Git commit SHA (ensures exact traceability), semantic versioning (communicates the nature of changes), and build number (simple sequential identifier). The best practice is to tag artefacts with the Git commit SHA for traceability and additionally with a semantic version for human readability.

**Immutability** means that once an artefact is published with a specific version tag, it should never be overwritten. If a fix is needed, a new version is published. This ensures that deployments are reproducible and that rollbacks deploy the exact same artefact that was previously running.

**Promotion** is the process of marking an artefact as approved for a higher environment. Rather than rebuilding the artefact for staging or production, the same artefact that passed CI tests is promoted. Promotion might involve retagging a Docker image, copying an artefact to a production-approved registry, or updating a metadata flag.

**Retention policies** prevent registries from growing unboundedly. Common policies include keeping the last N versions, keeping all versions newer than N days, and keeping all versions deployed to any environment. Artefacts for the currently deployed version should never be deleted.

**Security scanning** of artefacts should happen in the CI pipeline and continuously in the registry. Tools like Trivy, Snyk, and Clair scan container images for known vulnerabilities in OS packages and application dependencies. Registries like Harbor and ECR provide built-in scanning.

---

### Q7. How do you implement CI for infrastructure as code?

**Answer:**

Infrastructure as code (IaC) benefits from the same CI practices as application code, but with some important differences. IaC CI validates that infrastructure changes are syntactically correct, conform to policy, and produce the expected results before they are applied.

**Linting and validation** catch syntax errors and style issues early. For Terraform, this includes `terraform fmt` (formatting), `terraform validate` (syntax and type checking), and `tflint` (best practice rules). For CloudFormation, `cfn-lint` provides similar validation. For Kubernetes manifests, `kubeval` and `kubeconform` validate against the API schema.

```yaml
# Terraform CI pipeline stages
jobs:
  validate:
    steps:
      - run: terraform fmt -check -recursive
      - run: terraform init -backend=false
      - run: terraform validate
      - run: tflint --recursive

  security-scan:
    steps:
      - run: checkov -d .
      - run: tfsec .

  plan:
    steps:
      - run: terraform plan -out=plan.tfplan
      - run: terraform show -json plan.tfplan > plan.json
      # Post plan output as PR comment
```

**Policy-as-code** validation ensures that infrastructure changes comply with organisational policies. Tools like Checkov, tfsec, and Bridgecrew scan IaC for security misconfigurations. Open Policy Agent (OPA) and Sentinel enable custom policy rules.

**Plan review** is unique to IaC CI. Terraform's `plan` command shows what changes will be made without applying them. The plan output should be posted as a comment on the pull request so reviewers can see the exact infrastructure changes being proposed. Tools like Atlantis and Spacelift automate this workflow.

**Testing** IaC is more challenging than testing application code. Unit tests can validate Terraform modules using tools like Terratest (Go) or pytest-terraform (Python) by provisioning real infrastructure in a sandbox account, running assertions, and then destroying it. This is slow and expensive but provides high confidence.

**State management** in CI requires careful handling. Terraform state files contain sensitive information and must be stored securely (encrypted S3 bucket, Terraform Cloud). CI pipelines need appropriate credentials to access state, and concurrent pipeline runs must be prevented from corrupting state through locking mechanisms.

---

### Q8. What are CI anti-patterns to avoid?

**Answer:**

Understanding CI anti-patterns is as important as understanding best practices. These are common mistakes that undermine the value of continuous integration.

**Long-lived branches** defeat the purpose of CI by deferring integration. When a feature branch lives for weeks, the merge back to main becomes risky and painful. This is sometimes called "continuous isolation" rather than continuous integration. The solution is trunk-based development with short-lived branches (1-2 days maximum).

**Ignoring broken builds** normalises failure and degrades the team's feedback loop. If the build is frequently red and nobody fixes it, developers learn to ignore CI results. This leads to a state where CI provides no useful signal. The cultural norm must be that a broken build is the team's highest priority.

**Flaky tests** are tests that pass or fail intermittently without code changes. Flaky tests erode trust in the CI system. When developers cannot distinguish between a real failure and a flaky test, they retry builds until they pass, which is equivalent to ignoring test results. Flaky tests should be quarantined (marked as known-flaky and excluded from the critical path) and then fixed or deleted.

**Slow feedback loops** discourage frequent integration. If CI takes 45 minutes, developers will batch their commits to avoid waiting multiple times. The target is CI feedback within 10 minutes. Strategies for achieving this include parallelisation, caching, selective testing, and splitting the pipeline into fast and slow stages.

**Testing in CI only** means relying entirely on CI for feedback and not running tests locally before committing. This leads to more broken builds and slower feedback. Developers should be able to run at least the fast subset of tests locally before pushing.

**Insufficient test coverage** means the CI pipeline provides false confidence. A build that passes all tests is only meaningful if the tests cover the relevant behaviour. Teams should track code coverage as a trend (not an absolute target) and ensure that new code is accompanied by tests.

**Manual steps in the pipeline** undermine reproducibility and speed. Every manual step is a potential source of error and delay. If a pipeline requires someone to click a button, upload a file, or run a script manually, that step should be automated.

**Shared mutable state** between pipeline runs causes intermittent failures. If CI tests depend on a shared database that is modified by concurrent runs, tests will interfere with each other. Each pipeline run should have isolated resources (Docker containers, temporary databases, ephemeral environments).

---

### Q9. How do you implement security scanning in CI?

**Answer:**

Security scanning in CI, often called DevSecOps or shift-left security, integrates security checks into the development workflow so that vulnerabilities are detected before they reach production. A comprehensive CI security strategy includes multiple types of scanning.

**Static Application Security Testing (SAST)** analyses source code for security vulnerabilities without executing it. SAST tools identify issues like SQL injection, cross-site scripting, buffer overflows, and insecure cryptographic usage. Tools include SonarQube, Semgrep, CodeQL (GitHub), and Checkmarx. SAST should run on every pull request and block merges for critical findings.

**Software Composition Analysis (SCA)** identifies known vulnerabilities in third-party dependencies. Modern applications depend heavily on open-source libraries, and new vulnerabilities are discovered regularly. Tools include Snyk, Dependabot (GitHub), Renovate, and OWASP Dependency-Check. SCA should run on every build and generate alerts for new vulnerabilities in existing dependencies.

**Container image scanning** identifies vulnerabilities in the operating system packages and application dependencies within Docker images. Tools include Trivy, Grype, Clair, and built-in scanning in registries like ECR and Harbor. Image scanning should run during the Docker build stage and block images with critical vulnerabilities from being pushed to the registry.

**Secret detection** identifies accidentally committed secrets like API keys, passwords, and certificates. Tools include GitLeaks, TruffleHog, and git-secrets. Secret detection should run as a pre-commit hook locally and as a CI check on every push.

```yaml
# Security scanning stage in CI
security:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4
    - name: SAST scan
      run: semgrep --config=auto --error .
    - name: Dependency scan
      run: snyk test
    - name: Container scan
      run: trivy image myapp:${{ github.sha }}
    - name: Secret detection
      run: gitleaks detect --source .
```

**Handling findings** requires a clear process. Critical and high-severity findings should block the pipeline. Medium findings should generate warnings visible in the pull request. Low findings should be tracked for future remediation. All findings should be deduplicated and tracked in a security issue tracker to prevent alert fatigue.

---

### Q10. How do you handle CI for database migrations?

**Answer:**

Database migrations in CI require special attention because they modify stateful systems and can be difficult to reverse. A robust CI strategy for database migrations validates changes before they reach production.

**Migration file validation** ensures that migration files are syntactically correct and follow conventions. This includes checking SQL syntax, verifying naming conventions (sequential numbering, descriptive names), and ensuring that each migration has a corresponding rollback.

**Forward and rollback testing** applies each migration and its rollback against a test database to verify both directions work. This is typically done using a fresh database instance (Docker container) that is initialised with the current production schema.

```yaml
# Database migration CI
migration-test:
  services:
    postgres:
      image: postgres:16
      env:
        POSTGRES_DB: testdb
  steps:
    - run: flyway -url=jdbc:postgresql://postgres/testdb migrate
    - run: flyway -url=jdbc:postgresql://postgres/testdb validate
    - run: flyway -url=jdbc:postgresql://postgres/testdb undo
```

**Backward compatibility checks** verify that new migrations are compatible with the currently deployed application version. This is essential for zero-downtime deployments where the old application version runs alongside the new schema during the deployment window. Automated checks can verify that migrations only add columns (with defaults) or tables, and do not drop or rename columns used by the current version.

**Performance impact analysis** estimates the impact of migrations on production databases. Adding an index to a large table can lock the table for minutes. CI can measure migration execution time against a representative data volume and flag migrations that exceed a threshold.

**Schema drift detection** compares the expected schema (from migrations) against the actual production schema to detect manual changes that bypassed the migration process. This ensures that the migration history remains the authoritative source of truth for the database schema.

The key principle is that database migrations should be treated with the same rigour as application code: versioned, tested, reviewed, and deployed through automated pipelines. Skipping CI for database changes is one of the most common causes of production incidents.
