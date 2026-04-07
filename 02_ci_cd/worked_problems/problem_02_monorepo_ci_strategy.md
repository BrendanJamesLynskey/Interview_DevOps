# Problem 02: Monorepo CI Strategy

## Problem Statement

Your company has migrated 15 microservices from individual repositories into a single monorepo. Each service has its own Dockerfile, test suite, and Kubernetes manifests. Shared libraries are used across services. The current CI runs all 15 service pipelines on every commit, taking 45 minutes. Design a CI strategy that provides fast feedback while ensuring cross-service compatibility.

---

## Worked Solution

### Step 1: Analyse the Monorepo Structure

```
monorepo/
├── services/
│   ├── auth/           (Go, 3 min build)
│   ├── payments/       (Go, 4 min build)
│   ├── notifications/  (Python, 2 min build)
│   ├── ... (12 more services)
├── libs/
│   ├── common-go/      (shared by 8 Go services)
│   ├── common-python/  (shared by 4 Python services)
│   └── proto/          (protobuf definitions, shared by all)
├── infrastructure/
│   ├── terraform/
│   └── k8s-base/
└── tools/
    └── ci/
```

### Step 2: Build the Dependency Graph

Map which services depend on which shared libraries:

```
proto/ --> common-go/ --> auth, payments, orders, inventory, ...
proto/ --> common-python/ --> notifications, analytics, reporting, ...
```

A change to `proto/` affects all services. A change to `common-go/` affects 8 Go services. A change to `services/auth/` affects only the auth service.

### Step 3: Implement Change Detection

Create a script that determines affected services from the Git diff:

```bash
#!/bin/bash
# tools/ci/detect-changes.sh

CHANGED_FILES=$(git diff --name-only origin/main...HEAD)

AFFECTED_SERVICES=()

# Direct service changes
for file in $CHANGED_FILES; do
  if [[ $file == services/* ]]; then
    service=$(echo "$file" | cut -d/ -f2)
    AFFECTED_SERVICES+=("$service")
  fi
done

# Shared library changes - expand to dependent services
if echo "$CHANGED_FILES" | grep -q "^libs/proto/"; then
  # Proto changes affect all services
  AFFECTED_SERVICES+=($(ls services/))
elif echo "$CHANGED_FILES" | grep -q "^libs/common-go/"; then
  AFFECTED_SERVICES+=(auth payments orders inventory shipping catalog search recommendations)
elif echo "$CHANGED_FILES" | grep -q "^libs/common-python/"; then
  AFFECTED_SERVICES+=(notifications analytics reporting email-worker)
fi

# Deduplicate and output as JSON
echo "$AFFECTED_SERVICES" | tr ' ' '\n' | sort -u | jq -R -s -c 'split("\n") | map(select(. != ""))'
```

### Step 4: Design the Pipeline

```yaml
name: Monorepo CI
on:
  pull_request:
    branches: [main]

jobs:
  detect-changes:
    runs-on: ubuntu-latest
    outputs:
      services: ${{ steps.detect.outputs.services }}
      has_infra_changes: ${{ steps.detect.outputs.has_infra }}
      has_proto_changes: ${{ steps.detect.outputs.has_proto }}
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - id: detect
        run: |
          SERVICES=$(bash tools/ci/detect-changes.sh)
          echo "services=$SERVICES" >> $GITHUB_OUTPUT
          echo "has_infra=$(git diff --name-only origin/main...HEAD | grep -q '^infrastructure/' && echo true || echo false)" >> $GITHUB_OUTPUT
          echo "has_proto=$(git diff --name-only origin/main...HEAD | grep -q '^libs/proto/' && echo true || echo false)" >> $GITHUB_OUTPUT

  # Regenerate protobuf if proto files changed
  proto-gen:
    needs: detect-changes
    if: needs.detect-changes.outputs.has_proto_changes == 'true'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: make proto-generate
      - run: make proto-lint

  # Build and test each affected service in parallel
  service-ci:
    needs: [detect-changes, proto-gen]
    if: always() && needs.detect-changes.outputs.services != '[]'
    strategy:
      matrix:
        service: ${{ fromJson(needs.detect-changes.outputs.services) }}
      fail-fast: false
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build
        run: make -C services/${{ matrix.service }} build
      - name: Unit test
        run: make -C services/${{ matrix.service }} test-unit
      - name: Integration test
        run: make -C services/${{ matrix.service }} test-integration
      - name: Build Docker image
        run: docker build -t ${{ matrix.service }}:test services/${{ matrix.service }}
      - name: Scan image
        run: trivy image ${{ matrix.service }}:test

  # Infrastructure validation if infra files changed
  infra-validate:
    needs: detect-changes
    if: needs.detect-changes.outputs.has_infra_changes == 'true'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: terraform -chdir=infrastructure/terraform fmt -check
      - run: terraform -chdir=infrastructure/terraform validate
      - run: checkov -d infrastructure/terraform

  # Contract tests between affected services and their consumers
  contract-tests:
    needs: service-ci
    if: always() && needs.service-ci.result == 'success'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: make test-contracts
```

### Step 5: Implement Caching

Each service build should leverage caching to avoid redundant work:

- **Docker layer caching**: Use BuildKit cache mounts and registry-based caching
- **Dependency caching**: Cache Go modules, Python pip packages per service
- **Build output caching**: Cache compiled binaries for unchanged packages

```yaml
# Per-service caching example
- uses: actions/cache@v4
  with:
    path: |
      ~/.cache/go-build
      ~/go/pkg/mod
    key: go-${{ matrix.service }}-${{ hashFiles(format('services/{0}/go.sum', matrix.service)) }}
```

### Step 6: Optimise for Common Cases

| Change Type | Affected Pipelines | Expected Time |
|---|---|---|
| Single service change | 1 service pipeline | 4-6 minutes |
| Shared Go library change | 8 service pipelines (parallel) | 6-8 minutes |
| Proto change | All 15 pipelines (parallel) | 8-10 minutes |
| Infrastructure change | Terraform validation only | 3 minutes |
| Documentation only | No pipelines (skip CI) | 0 minutes |

### Step 7: Main Branch Pipeline Additions

On merge to main, additionally:
1. Build and push Docker images for affected services to the container registry
2. Update Kubernetes manifests in the GitOps repository
3. Run E2E tests against the staging environment
4. Trigger production canary deployments for affected services

### Step 8: Results

- Average PR pipeline time: from 45 minutes to 5-8 minutes (for typical single-service changes)
- Worst-case PR pipeline time: 10 minutes (proto change affecting all services, run in parallel)
- CI runner costs: reduced by approximately 70% (only affected services are built)
- Cross-service compatibility: maintained through contract tests and shared library builds
