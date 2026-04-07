# Problem 03: GitOps Workflow

## Problem Statement

Your team is migrating from a Jenkins-based deployment pipeline (where Jenkins directly applies kubectl commands) to a GitOps workflow using ArgoCD. You have 12 microservices running on 2 Kubernetes clusters (staging and production). Design the complete GitOps workflow, including repository structure, promotion process, and migration plan.

---

## Worked Solution

### Step 1: Design the Repository Structure

```
# Manifests repository
k8s-manifests/
├── apps/                          # ArgoCD Application definitions
│   ├── staging/
│   │   ├── app-of-apps.yaml       # Parent Application for staging
│   │   ├── auth-service.yaml
│   │   ├── order-service.yaml
│   │   └── ... (12 services)
│   └── production/
│       ├── app-of-apps.yaml
│       ├── auth-service.yaml
│       └── ...
├── services/                      # Service manifests
│   ├── auth-service/
│   │   ├── base/
│   │   │   ├── kustomization.yaml
│   │   │   ├── deployment.yaml
│   │   │   ├── service.yaml
│   │   │   ├── hpa.yaml
│   │   │   └── networkpolicy.yaml
│   │   ├── staging/
│   │   │   ├── kustomization.yaml
│   │   │   └── patches/
│   │   │       ├── replicas.yaml
│   │   │       └── resources.yaml
│   │   └── production/
│   │       ├── kustomization.yaml
│   │       └── patches/
│   │           ├── replicas.yaml
│   │           └── resources.yaml
│   ├── order-service/
│   │   └── ... (same structure)
│   └── ...
└── infrastructure/               # Cluster infrastructure
    ├── cert-manager/
    ├── ingress-nginx/
    ├── monitoring/
    └── external-secrets/
```

### Step 2: Define the Base Manifests

```yaml
# services/auth-service/base/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
  - hpa.yaml
  - networkpolicy.yaml

# services/auth-service/production/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - ../base
images:
  - name: auth-service
    newName: registry.example.com/auth-service
    newTag: abc123  # Updated by CI
patches:
  - path: patches/replicas.yaml
  - path: patches/resources.yaml
```

### Step 3: Configure ArgoCD Applications

```yaml
# apps/production/auth-service.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: auth-service-production
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: production-services
  source:
    repoURL: https://github.com/org/k8s-manifests.git
    targetRevision: main
    path: services/auth-service/production
  destination:
    server: https://production.k8s.example.com
    namespace: auth-service
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
      - ApplyOutOfSyncOnly=true
    retry:
      limit: 3
      backoff:
        duration: 10s
        maxDuration: 2m
        factor: 2
```

### Step 4: Design the CI Pipeline (Application Repo)

The CI pipeline builds the image and updates the manifests repo:

```yaml
# In each service's application repository
name: CI
on:
  push:
    branches: [main]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: make test
      - run: make build
      - run: |
          docker build -t registry.example.com/auth-service:${{ github.sha }} .
          docker push registry.example.com/auth-service:${{ github.sha }}

  update-staging-manifests:
    needs: build-and-test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          repository: org/k8s-manifests
          token: ${{ secrets.MANIFEST_REPO_TOKEN }}
      - run: |
          cd services/auth-service/staging
          kustomize edit set image auth-service=registry.example.com/auth-service:${{ github.sha }}
          git config user.name "CI Bot"
          git config user.email "ci@example.com"
          git add .
          git commit -m "Deploy auth-service ${{ github.sha }} to staging"
          git push
```

### Step 5: Design the Promotion Workflow

Promotion from staging to production uses a pull request:

```yaml
# .github/workflows/promote.yml (in manifests repo)
name: Promote to Production
on:
  workflow_dispatch:
    inputs:
      service:
        description: 'Service to promote'
        required: true
      image_tag:
        description: 'Image tag to promote'
        required: true

jobs:
  promote:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: |
          cd services/${{ inputs.service }}/production
          kustomize edit set image ${{ inputs.service }}=registry.example.com/${{ inputs.service }}:${{ inputs.image_tag }}
      - name: Create PR
        uses: peter-evans/create-pull-request@v6
        with:
          title: "Promote ${{ inputs.service }} (${{ inputs.image_tag }}) to production"
          branch: "promote/${{ inputs.service }}/${{ inputs.image_tag }}"
          body: |
            Promoting ${{ inputs.service }} version ${{ inputs.image_tag }} to production.
            This image has been validated in staging.
          reviewers: "platform-team"
```

### Step 6: Migration Plan

**Week 1-2: Setup**
- Install ArgoCD on both clusters
- Create the manifests repository with the defined structure
- Migrate manifests for 2 pilot services from Jenkins to the manifests repo
- Configure ArgoCD Applications for pilot services in staging

**Week 3-4: Staging validation**
- Run pilot services through the full GitOps workflow in staging
- Validate automated sync, drift correction, and rollback
- Update CI pipelines for pilot services to update manifests repo
- Disable Jenkins deployment for pilot services in staging

**Week 5-8: Production pilot**
- Enable GitOps for pilot services in production
- Monitor for issues (sync failures, permission problems)
- Document runbooks for common GitOps operations
- Train the team on ArgoCD UI and CLI

**Week 9-16: Full migration**
- Migrate remaining 10 services in batches of 3-4 per week
- Each batch follows: migrate manifests, update CI, enable ArgoCD, disable Jenkins
- Decommission Jenkins deployment jobs as services migrate

**Week 17+: Optimization**
- Implement ApplicationSets for automated Application creation
- Add automated promotion from staging to production
- Implement ArgoCD notifications for Slack integration
- Decommission Jenkins deployment infrastructure

### Step 7: Rollback Procedure

```bash
# Option 1: Git revert (preferred)
cd k8s-manifests
git revert HEAD  # Reverts the last manifest change
git push

# Option 2: ArgoCD CLI
argocd app rollback auth-service-production

# Option 3: ArgoCD UI
# Navigate to the application, click History, select previous revision, click Rollback
```
