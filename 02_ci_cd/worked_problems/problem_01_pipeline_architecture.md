# Problem 01: Pipeline Architecture

## Problem Statement

You are designing a CI/CD pipeline for a Python-based REST API that connects to a PostgreSQL database and a Redis cache. The service runs on Kubernetes and receives approximately 10,000 requests per second. The team deploys multiple times per day and requires zero-downtime deployments. Design the complete pipeline from code commit to production deployment.

---

## Worked Solution

### Step 1: Define Pipeline Requirements

- Fast feedback on pull requests (under 10 minutes)
- Zero-downtime production deployments
- Automated rollback on failure
- Security scanning integrated into the pipeline
- Artefact immutability (build once, deploy everywhere)
- Database migration safety

### Step 2: Design the Pull Request Pipeline

```yaml
name: PR Pipeline
on:
  pull_request:
    branches: [main]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install ruff mypy
      - run: ruff check .
      - run: mypy src/

  unit-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
      - run: pip install -r requirements.txt -r requirements-test.txt
      - run: pytest tests/unit/ --cov=src --cov-report=xml
      - uses: actions/upload-artifact@v4
        with:
          name: coverage
          path: coverage.xml

  integration-test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_DB: testdb
          POSTGRES_PASSWORD: testpass
        ports: ["5432:5432"]
      redis:
        image: redis:7
        ports: ["6379:6379"]
    steps:
      - uses: actions/checkout@v4
      - run: pip install -r requirements.txt -r requirements-test.txt
      - run: pytest tests/integration/
        env:
          DATABASE_URL: postgresql://postgres:testpass@localhost:5432/testdb
          REDIS_URL: redis://localhost:6379

  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pip install safety semgrep
      - run: safety check -r requirements.txt
      - run: semgrep --config=auto --error src/
```

### Step 3: Design the Main Branch Pipeline

```yaml
name: Deploy Pipeline
on:
  push:
    branches: [main]

jobs:
  # Reuse PR pipeline checks
  validate:
    uses: ./.github/workflows/pr-pipeline.yml

  build:
    needs: validate
    runs-on: ubuntu-latest
    outputs:
      image_tag: ${{ steps.meta.outputs.tags }}
    steps:
      - uses: actions/checkout@v4
      - id: meta
        uses: docker/metadata-action@v5
        with:
          images: registry.example.com/api-service
          tags: |
            type=sha,prefix=
      - uses: docker/build-push-action@v5
        with:
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          cache-from: type=registry,ref=registry.example.com/api-service:buildcache
          cache-to: type=registry,ref=registry.example.com/api-service:buildcache

  scan-image:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: trivy image --exit-code 1 --severity HIGH,CRITICAL registry.example.com/api-service:${{ needs.build.outputs.image_tag }}

  deploy-staging:
    needs: [build, scan-image]
    runs-on: ubuntu-latest
    environment: staging
    steps:
      - uses: actions/checkout@v4
      - run: |
          cd manifests/staging
          kustomize edit set image api-service=registry.example.com/api-service:${{ needs.build.outputs.image_tag }}
          kubectl apply -k .
      - run: kubectl rollout status deployment/api-service -n staging --timeout=300s
      - run: pytest tests/smoke/ --base-url=https://staging.example.com

  deploy-production:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - run: |
          # Update ArgoCD Rollout with new image
          cd manifests/production
          kustomize edit set image api-service=registry.example.com/api-service:${{ needs.build.outputs.image_tag }}
          git add . && git commit -m "Deploy ${{ needs.build.outputs.image_tag }}" && git push
          # ArgoCD detects the change and initiates canary rollout
```

### Step 4: Design the Canary Rollout Strategy

```yaml
# Argo Rollout for production
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: api-service
spec:
  replicas: 20
  strategy:
    canary:
      steps:
        - setWeight: 5
        - pause: { duration: 2m }
        - analysis:
            templates:
              - templateName: error-rate-check
        - setWeight: 25
        - pause: { duration: 5m }
        - analysis:
            templates:
              - templateName: error-rate-check
        - setWeight: 50
        - pause: { duration: 5m }
        - setWeight: 100
      canaryService: api-service-canary
      stableService: api-service-stable
---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: error-rate-check
spec:
  metrics:
    - name: error-rate
      interval: 30s
      successCondition: result[0] < 0.01
      provider:
        prometheus:
          address: http://prometheus:9090
          query: |
            sum(rate(http_requests_total{service="api-service-canary",status=~"5.."}[2m]))
            /
            sum(rate(http_requests_total{service="api-service-canary"}[2m]))
```

### Step 5: Handle Database Migrations

Database migrations run as a separate step before the application deployment:

1. CI validates migration syntax and compatibility
2. A Kubernetes Job runs migrations against the production database
3. Migrations use the expand-and-contract pattern for backward compatibility
4. The application deployment proceeds only after migrations succeed
5. If the application deployment fails, the database changes remain (they were designed to be backward compatible)

### Step 6: Rollback Procedure

Automated rollback triggers when:
- Canary analysis detects error rate above 1%
- Canary analysis detects p99 latency above 500ms
- Health checks fail for more than 60 seconds

Manual rollback is available through:
- ArgoCD UI (one-click rollback to previous revision)
- CLI: `kubectl argo rollouts undo api-service`
- Git revert: revert the manifest change and let ArgoCD sync

### Step 7: Pipeline Metrics

Track the following metrics:
- PR pipeline duration: target under 8 minutes
- Deploy pipeline duration: target under 20 minutes (excluding canary bake time)
- Deployment success rate: target above 98%
- Canary rollback rate: track as an indicator of test coverage gaps
- Time from merge to production traffic: target under 30 minutes
