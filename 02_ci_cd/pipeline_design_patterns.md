# Pipeline Design Patterns

## Overview

Well-designed CI/CD pipelines are the backbone of DevOps automation. This file covers common pipeline design patterns, anti-patterns, and architectural decisions for interview preparation.

---

### Q1. What is the fan-out/fan-in pipeline pattern?

**Answer:**

The fan-out/fan-in pattern is a pipeline design where a single trigger initiates multiple parallel jobs (fan-out), and a subsequent stage waits for all parallel jobs to complete before proceeding (fan-in). This pattern is essential for optimising pipeline execution time by running independent tasks concurrently.

In the fan-out phase, tasks that do not depend on each other execute simultaneously. Common examples include running unit tests for different modules, executing linting and security scanning in parallel, building container images for different architectures, and running tests against multiple database versions or runtime versions.

In the fan-in phase, a downstream job aggregates the results of all parallel jobs. This might be a deployment step that only proceeds if all tests pass, a reporting step that combines coverage reports, or a notification step that summarises results.

```yaml
# GitHub Actions fan-out/fan-in example
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - run: make lint

  test-unit:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        module: [auth, api, worker, scheduler]
    steps:
      - run: make test-unit MODULE=${{ matrix.module }}

  test-security:
    runs-on: ubuntu-latest
    steps:
      - run: make security-scan

  # Fan-in: deploy only after all parallel jobs succeed
  deploy:
    needs: [lint, test-unit, test-security]
    runs-on: ubuntu-latest
    steps:
      - run: make deploy
```

The benefit is reduced total pipeline time. If unit tests take 8 minutes, security scanning takes 5 minutes, and linting takes 2 minutes, running them sequentially takes 15 minutes. Running them in parallel takes only 8 minutes (the duration of the longest job). For large projects with many test suites, the time savings are substantial.

The trade-off is increased resource consumption. Parallel jobs require more CI runners executing simultaneously, which can increase costs or cause queue contention if runner capacity is limited. Teams must balance parallelism with available resources.

---

### Q2. What is the diamond pipeline pattern?

**Answer:**

The diamond pipeline pattern is a variation of fan-out/fan-in where parallel branches share a common predecessor and a common successor, forming a diamond shape when visualised. This pattern is common in pipelines that need to perform different types of validation on the same build artefact.

```
        Build
       /     \
    Tests    Security
       \     /
       Deploy
```

The build stage produces an artefact (Docker image, compiled binary). This artefact is then validated in parallel by different concerns: functional tests verify correctness, security scans verify safety, compliance checks verify regulatory requirements, and performance tests verify efficiency. Only when all validations pass does the pipeline proceed to deployment.

The key design principle is that all parallel branches operate on the same artefact. The artefact is built once and passed (through artefact storage or registry) to all validation stages. This ensures that what was tested is exactly what is deployed.

```yaml
# GitLab CI diamond pattern
stages:
  - build
  - validate
  - deploy

build:
  stage: build
  script:
    - docker build -t myapp:$CI_COMMIT_SHA .
    - docker push registry.example.com/myapp:$CI_COMMIT_SHA

test:
  stage: validate
  script:
    - docker pull registry.example.com/myapp:$CI_COMMIT_SHA
    - docker run myapp:$CI_COMMIT_SHA make test

security-scan:
  stage: validate
  script:
    - trivy image registry.example.com/myapp:$CI_COMMIT_SHA

compliance-check:
  stage: validate
  script:
    - conftest test deployment.yaml

deploy:
  stage: deploy
  script:
    - kubectl set image deployment/myapp myapp=registry.example.com/myapp:$CI_COMMIT_SHA
```

This pattern is particularly useful in regulated environments where multiple types of validation are required before deployment. Each validation concern is independently maintainable and can be updated without affecting the others.

---

### Q3. How do you design pipelines for monorepo projects?

**Answer:**

Monorepo pipelines must solve the challenge of building and testing only the components affected by a change, while still ensuring that cross-component interactions are validated. Several patterns address this.

**Path-based triggering** configures pipelines to run only when files in specific paths change. This is the simplest approach and is supported natively by most CI platforms.

```yaml
# GitHub Actions path-based triggering
on:
  push:
    paths:
      - 'services/auth/**'
      - 'libs/common/**'

jobs:
  build-auth:
    if: contains(github.event.commits.*.modified, 'services/auth/')
    steps:
      - run: make -C services/auth build test
```

**Dependency-aware triggering** extends path-based triggering by understanding the dependency graph between components. If a shared library changes, all services that depend on it should be rebuilt and tested. Build tools like Bazel, Nx, and Turborepo provide this capability automatically.

**Meta-pipeline pattern** uses a lightweight orchestrator pipeline that analyses the changed files, determines which component pipelines to trigger, and dispatches them. Each component has its own pipeline definition that is invoked only when needed.

```yaml
# Meta-pipeline that dispatches component pipelines
jobs:
  detect-changes:
    outputs:
      services: ${{ steps.changes.outputs.services }}
    steps:
      - id: changes
        run: |
          SERVICES=$(git diff --name-only HEAD~1 | grep "^services/" | cut -d/ -f2 | sort -u | jq -R -s -c 'split("\n") | map(select(. != ""))')
          echo "services=$SERVICES" >> $GITHUB_OUTPUT

  build:
    needs: detect-changes
    strategy:
      matrix:
        service: ${{ fromJson(needs.detect-changes.outputs.services) }}
    steps:
      - run: make -C services/${{ matrix.service }} build test
```

**Shared validation** runs cross-component tests after individual component pipelines complete. This catches integration issues between components that individual component tests miss. Contract tests, E2E tests, and integration tests are typically run in this shared validation stage.

The trade-off in monorepo pipeline design is between simplicity and efficiency. Path-based triggering is simple but may miss dependency-related changes. Dependency-aware triggering is comprehensive but requires tooling investment. Most organisations start with path-based triggering and add dependency awareness as the monorepo grows.

---

### Q4. What is the environment promotion pattern?

**Answer:**

The environment promotion pattern moves a single build artefact through a sequence of increasingly production-like environments, with validation gates between each promotion. This pattern ensures that what reaches production has been thoroughly validated in representative environments.

A typical promotion sequence is: CI (build and unit tests) then development (integration tests) then staging (acceptance tests and performance tests) then production (canary and full rollout). The same artefact (identified by a unique version or Git SHA) is deployed to each environment.

```
Build --> Dev --> Staging --> Production
  CI       QA     Perf/UAT    Canary --> Full
```

**Promotion gates** between environments can be automated or manual. Automated gates check that all tests in the current environment passed, that security scans are clean, and that performance baselines are met. Manual gates require human approval, typically from a product owner (for UAT) or a release manager (for production).

**GitOps promotion** implements this pattern through Git operations. Each environment has a directory in a GitOps repository. Promotion from staging to production means updating the image tag in the production directory, which can be done through a pull request with appropriate approvals.

```
manifests/
├── dev/
│   └── deployment.yaml      # image: myapp:abc123
├── staging/
│   └── deployment.yaml      # image: myapp:abc123
└── production/
    └── deployment.yaml      # image: myapp:def456 (previous version)
```

**Promotion automation** tools include ArgoCD Image Updater (automatically updates image tags when new images are pushed), Flux Image Automation (similar capability for Flux), and custom scripts that update manifests and create pull requests.

The key principle is that artefacts are promoted, not rebuilt. If the staging artefact were rebuilt for production, the production artefact might differ from what was tested due to non-deterministic build processes, updated dependencies, or changed build environments. Promotion of immutable artefacts guarantees that production receives exactly what was tested.

---

### Q5. How do you handle pipeline failures gracefully?

**Answer:**

Pipeline failures are inevitable, and how they are handled determines the team's experience with CI/CD. Graceful failure handling includes clear error reporting, automated recovery where possible, and fast human intervention when needed.

**Clear error reporting** is the foundation. Pipeline failures should produce actionable error messages that help developers identify the problem quickly. This includes preserving build logs, capturing test failure reports with details and stack traces, annotating pull requests with failure summaries, and sending notifications to the responsible team.

**Retry logic** handles transient failures like network timeouts, registry throttling, and flaky infrastructure. Most CI platforms support step-level retry configuration. Retries should be limited (typically 2-3 attempts) and should include backoff to avoid hammering a failing service.

```yaml
# GitHub Actions retry logic
steps:
  - uses: nick-fields/retry@v2
    with:
      timeout_minutes: 10
      max_attempts: 3
      command: make test-integration
```

**Fallback strategies** provide alternative paths when primary resources are unavailable. If the primary container registry is down, fall back to a mirror. If the primary CI runner pool is full, fall back to a secondary pool. If an external dependency is unavailable, use cached results or skip non-critical checks.

**Partial failure handling** allows the pipeline to continue past non-critical failures. Security scanning might find low-severity issues that should be reported but not block the deployment. Performance tests might show minor regressions that should be investigated but not block the release. The pipeline should distinguish between blocking and non-blocking failures.

**Failure notifications** should be targeted and actionable. Notify the author of the change that caused the failure, not the entire team. Include a direct link to the failed step, a summary of the error, and suggested remediation steps. Avoid notification fatigue by not alerting on known flaky tests or expected failures.

**Post-failure cleanup** ensures that failed pipeline runs do not leave orphaned resources. Ephemeral environments, test databases, and temporary cloud resources should be cleaned up even if the pipeline fails. CI platforms support cleanup steps that run regardless of pipeline status (GitHub Actions: `if: always()`, GitLab CI: `after_script`).

---

### Q6. What is the trunk-based pipeline pattern?

**Answer:**

The trunk-based pipeline pattern is designed for teams practising trunk-based development, where all developers integrate directly to the main branch (or through very short-lived feature branches). The pipeline design reflects the assumption that every commit to main is a release candidate.

The pattern has two pipeline paths. **The pull request pipeline** runs on every pull request and provides fast feedback to the developer. It includes linting, unit tests, integration tests, and security scanning. This pipeline must be fast (under 10 minutes) to support frequent pull requests.

**The main branch pipeline** runs on every merge to main and performs the full deployment sequence. It includes everything in the PR pipeline plus building and publishing artefacts, deploying to staging, running extended tests (performance, E2E), and deploying to production (with canary or progressive rollout).

```yaml
# Trunk-based pipeline design
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  # Fast feedback for PRs
  validate:
    runs-on: ubuntu-latest
    steps:
      - run: make lint test-unit test-integration

  # Full deployment on merge to main
  deploy-staging:
    if: github.ref == 'refs/heads/main'
    needs: validate
    steps:
      - run: make build push deploy-staging

  deploy-production:
    if: github.ref == 'refs/heads/main'
    needs: deploy-staging
    steps:
      - run: make deploy-production-canary
      - run: make verify-canary
      - run: make deploy-production-full
```

The key design consideration is that every merge to main triggers a production deployment. This requires high confidence in the automated test suite. Feature flags are used to deploy incomplete features safely. The pipeline includes automated canary analysis and rollback to catch issues that tests miss.

This pattern is simpler than patterns that support multiple long-lived branches because there is only one deployable branch. It aligns with the DevOps principle of small, frequent releases and provides the fastest path from code change to production.

---

### Q7. How do you implement pipeline observability?

**Answer:**

Pipeline observability is the practice of monitoring, measuring, and understanding the behaviour of CI/CD pipelines. Just as production applications need observability, pipelines need visibility into their performance, reliability, and usage patterns.

**Pipeline metrics** should be collected and tracked over time:
- Build duration (p50, p95, p99) by pipeline and stage
- Build success rate by pipeline and stage
- Queue time (time waiting for a runner to become available)
- Flaky test rate (tests that intermittently fail)
- Artefact size trends
- Resource utilisation of CI runners

**Pipeline dashboards** provide real-time visibility into pipeline health. A team dashboard might show the current status of the main branch pipeline, recent failures and their causes, build duration trends over the past week, and queue depth and runner utilisation.

```python
# Example: Exporting pipeline metrics to Prometheus
from prometheus_client import Histogram, Counter

pipeline_duration = Histogram(
    'pipeline_duration_seconds',
    'Pipeline execution duration',
    ['pipeline', 'stage', 'status']
)

pipeline_runs = Counter(
    'pipeline_runs_total',
    'Total pipeline runs',
    ['pipeline', 'status']
)
```

**Pipeline alerts** notify the team of systemic issues. Alert when the build success rate drops below a threshold, when build duration exceeds a baseline by more than 50%, when queue times indicate runner capacity issues, or when a specific test becomes flaky.

**Build insights** tools provide analytics on pipeline performance. GitHub Actions provides workflow run analytics. GitLab provides CI/CD analytics dashboards. Third-party tools like BuildPulse (flaky test detection), Trunk (CI analytics), and Datadog CI Visibility provide deeper analysis.

**Cost tracking** for CI/CD is important because pipeline infrastructure can be a significant expense. Track runner minutes consumed, cloud resource costs for ephemeral environments, and artefact storage costs. Correlate costs with teams and projects to enable informed decisions about pipeline optimisation.

---

### Q8. What is the matrix pipeline pattern?

**Answer:**

The matrix pipeline pattern runs the same set of steps across multiple combinations of parameters, such as operating systems, language versions, or database versions. This pattern is essential for libraries and applications that must support multiple environments.

```yaml
# GitHub Actions matrix strategy
jobs:
  test:
    strategy:
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]
        node-version: [18, 20, 22]
        exclude:
          - os: macos-latest
            node-version: 18
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
      - run: npm test
```

The matrix pattern generates a Cartesian product of all parameter combinations. In the example above, this produces 8 jobs (3 OS x 3 versions minus 1 exclusion). Each combination runs independently, providing comprehensive coverage of the supported environment matrix.

**Matrix optimisation** is important because the number of combinations can grow quickly. Strategies include running the full matrix only on the main branch and a subset on pull requests, using `fail-fast: true` to cancel remaining matrix jobs when one fails (if any failure means the PR needs fixing), excluding known-unsupported combinations, and using `include` to add specific combinations that are not part of the Cartesian product.

**Dynamic matrices** generate the matrix parameters programmatically rather than hardcoding them. This is useful when the list of targets (services, modules, environments) changes frequently. A preliminary job detects the targets and passes them to the matrix strategy.

The matrix pattern is particularly valuable for open-source libraries that must support multiple language runtimes, operating systems, and dependency versions. For internal services that run in a single controlled environment, a matrix is less necessary because the target environment is known and fixed.

---

### Q9. How do you implement pipeline-as-code reuse across teams?

**Answer:**

As the number of teams and repositories grows, maintaining individual pipeline definitions for each project becomes unsustainable. Pipeline reuse patterns enable a platform team to provide standardised, maintained pipeline components that product teams can consume.

**Reusable workflows** (GitHub Actions) allow a workflow to be defined in one repository and called from other repositories. The reusable workflow defines inputs, outputs, and secrets, and the calling workflow provides values for these parameters.

```yaml
# Reusable workflow in .github/workflows/deploy.yml (shared repo)
on:
  workflow_call:
    inputs:
      environment:
        required: true
        type: string
      image:
        required: true
        type: string

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: ${{ inputs.environment }}
    steps:
      - run: kubectl set image deployment/app app=${{ inputs.image }}

# Calling workflow in a product repo
jobs:
  deploy:
    uses: org/shared-workflows/.github/workflows/deploy.yml@main
    with:
      environment: production
      image: myapp:${{ github.sha }}
```

**Shared CI includes** (GitLab CI) allow pipeline components to be included from other files, repositories, or templates. GitLab provides built-in templates for common tasks like SAST scanning, container scanning, and Kubernetes deployment.

**Jenkins shared libraries** provide reusable Groovy functions and pipeline steps that can be imported into any Jenkinsfile. The shared library is maintained by the platform team and consumed by product teams.

**Composite actions** (GitHub Actions) package multiple steps into a single reusable action that can be versioned and distributed. This is useful for encapsulating common sequences like "build and push a Docker image" or "run Terraform plan and post the output as a PR comment."

The key principle is that reusable pipeline components should be versioned (using Git tags) so that consuming teams can pin to a specific version and upgrade at their own pace. Breaking changes to shared components should follow semantic versioning, and migration guides should be provided.

---

### Q10. How do you handle long-running pipelines?

**Answer:**

Long-running pipelines (30+ minutes) are a common problem that degrades developer experience and slows down delivery. Several strategies address this challenge.

**Pipeline splitting** separates fast-feedback checks from slow validation. A fast pipeline (under 10 minutes) runs on every pull request and provides immediate feedback on linting, unit tests, and basic integration tests. A slow pipeline runs on merge to main and includes performance tests, full E2E suites, and extended security scanning. This ensures developers get fast feedback on their changes while still maintaining comprehensive validation.

**Test parallelisation** distributes test execution across multiple runners. Large test suites can be split by file, by test class, or by time (balancing execution time across shards). Tools like Jest, pytest-xdist, and RSpec support built-in parallelisation.

**Selective testing** runs only tests affected by the change. Code coverage data from previous runs can identify which tests cover which source files. When a source file changes, only the tests that cover that file need to run. Tools like `jest --changedSince` and Bazel's test targeting provide this capability.

**Incremental builds** reuse build outputs from previous runs. Docker layer caching, build tool caching (Gradle, Maven, npm), and remote build caches reduce rebuild time. The goal is that unchanged components are not rebuilt.

**Asynchronous validation** runs slow checks after deployment rather than before. Performance tests and extended E2E suites can run against the staging deployment while the pipeline continues with the canary production deployment. If the async checks fail, the production deployment is halted or rolled back.

**Pipeline profiling** identifies the specific steps and tests that consume the most time. Regularly review pipeline execution data to find optimisation opportunities. A single slow test or an unoptimised Docker build can add minutes to every pipeline run.

The target for pull request pipelines is under 10 minutes. The target for main branch pipelines is under 30 minutes including deployment. If these targets cannot be met, the pipeline design should be revisited.
