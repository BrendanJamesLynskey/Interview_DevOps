# GitOps Patterns

## Overview

GitOps is an operational framework that uses Git as the single source of truth for declarative infrastructure and application configuration. This file covers GitOps principles, tools, and patterns for DevOps interviews.

---

### Q1. What are the core principles of GitOps?

**Answer:**

GitOps was coined by Weaveworks and is built on four core principles that extend DevOps practices to operations.

**Declarative configuration**: The entire system (infrastructure and applications) is described declaratively. Rather than writing scripts that execute steps, you declare the desired end state. Kubernetes manifests, Helm charts, and Terraform configurations are examples of declarative formats.

**Version controlled**: All declarations are stored in Git. This provides a complete audit trail of every change, the ability to review changes through pull requests, the ability to roll back to any previous state through Git revert, and a single source of truth that the entire team can access.

**Automatically applied**: Changes merged to the main branch are automatically applied to the target environment. This can be push-based (CI pipeline applies changes on merge) or pull-based (an agent in the target environment detects changes and applies them).

**Continuously reconciled**: Software agents continuously compare the actual state of the system with the desired state in Git. If drift is detected (someone made a manual change), the agent corrects it by reapplying the desired state from Git. This self-healing property ensures that the running system always matches what is declared in Git.

The pull-based model is generally preferred for Kubernetes environments because it does not require exposing cluster credentials to the CI system. The GitOps operator (ArgoCD, Flux) runs inside the cluster and pulls changes from Git, requiring only outbound network access to the Git repository.

---

### Q2. How does ArgoCD implement GitOps?

**Answer:**

ArgoCD is a declarative, GitOps continuous delivery tool for Kubernetes. It is a CNCF graduated project and one of the most widely adopted GitOps tools.

ArgoCD runs inside the Kubernetes cluster and continuously monitors Git repositories containing Kubernetes manifests. When it detects that the desired state in Git differs from the actual state in the cluster, it synchronises the cluster to match Git.

**Application definition**: Each managed application is defined as an ArgoCD Application resource:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-service
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/org/k8s-manifests.git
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
    retry:
      limit: 5
      backoff:
        duration: 5s
        maxDuration: 3m
        factor: 2
```

**Sync policies** control how ArgoCD applies changes. `automated` enables automatic synchronisation when Git changes. `prune` removes resources that exist in the cluster but not in Git. `selfHeal` corrects manual changes that cause drift.

**Application of Applications** (App of Apps) pattern manages multiple applications through a single parent application. The parent application points to a directory containing Application definitions, enabling management of an entire platform through a single entry point.

**ApplicationSets** automate the generation of Applications based on templates. This is useful for deploying the same application to multiple clusters or environments, or for automatically creating Applications for new microservices.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: my-service
spec:
  generators:
    - list:
        elements:
          - cluster: staging
            url: https://staging.k8s.example.com
          - cluster: production
            url: https://production.k8s.example.com
  template:
    metadata:
      name: 'my-service-{{cluster}}'
    spec:
      source:
        repoURL: https://github.com/org/manifests.git
        path: 'services/my-service/{{cluster}}'
      destination:
        server: '{{url}}'
```

---

### Q3. How does Flux implement GitOps?

**Answer:**

Flux is a set of continuous delivery solutions for Kubernetes that is CNCF graduated. Unlike ArgoCD's single-binary approach, Flux is composed of specialised controllers that each handle a specific aspect of GitOps.

**Source Controller** manages the connection to Git repositories, Helm repositories, and S3-compatible storage. It periodically fetches the latest revision and makes it available to other controllers.

**Kustomize Controller** reconciles Kubernetes resources from Kustomize overlays and plain YAML manifests. It applies the desired state from Git to the cluster and continuously ensures they match.

**Helm Controller** reconciles Helm chart releases. It manages the lifecycle of Helm releases based on HelmRelease custom resources.

**Notification Controller** handles events and alerts, integrating with Slack, Teams, GitHub, and other platforms to notify teams of sync status and drift.

```yaml
# Flux GitRepository source
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: k8s-manifests
  namespace: flux-system
spec:
  interval: 1m
  url: https://github.com/org/k8s-manifests.git
  ref:
    branch: main
---
# Flux Kustomization
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: my-service
  namespace: flux-system
spec:
  interval: 5m
  path: ./services/my-service/production
  prune: true
  sourceRef:
    kind: GitRepository
    name: k8s-manifests
  healthChecks:
    - apiVersion: apps/v1
      kind: Deployment
      name: my-service
      namespace: my-service
```

**Flux vs ArgoCD**: Flux follows a more Kubernetes-native approach with multiple specialised controllers, while ArgoCD provides a more opinionated, all-in-one solution with a rich web UI. Flux is often preferred by teams that value composability and minimal overhead. ArgoCD is preferred by teams that value a comprehensive UI and built-in features like RBAC and SSO.

---

### Q4. What is the recommended Git repository structure for GitOps?

**Answer:**

The Git repository structure for GitOps significantly impacts maintainability, security, and workflow efficiency. Several patterns are common.

**Separate repos for application code and deployment manifests** is the recommended approach. The application repository contains source code and Dockerfile. The manifests repository contains Kubernetes manifests, Helm values, and environment-specific configuration.

```
# Application repo (one per service)
my-service/
├── src/
├── Dockerfile
├── .github/workflows/ci.yml
└── README.md

# Manifests repo (shared)
k8s-manifests/
├── services/
│   ├── my-service/
│   │   ├── base/
│   │   │   ├── deployment.yaml
│   │   │   ├── service.yaml
│   │   │   └── kustomization.yaml
│   │   ├── staging/
│   │   │   ├── kustomization.yaml
│   │   │   └── patches/
│   │   └── production/
│   │       ├── kustomization.yaml
│   │       └── patches/
│   ├── other-service/
│   │   └── ...
├── infrastructure/
│   ├── cert-manager/
│   ├── ingress-nginx/
│   └── monitoring/
└── clusters/
    ├── staging/
    └── production/
```

**Environment branching** (using branches for environments: staging branch, production branch) is generally discouraged because it complicates promotion workflows and makes it difficult to see the difference between environments. Directory-based separation within a single branch is preferred.

**Kustomize overlays** are a common pattern for managing environment differences. A base directory contains the common manifests, and overlay directories contain environment-specific patches:

```yaml
# base/kustomization.yaml
resources:
  - deployment.yaml
  - service.yaml

# production/kustomization.yaml
resources:
  - ../base
patches:
  - path: patches/replicas.yaml
  - path: patches/resources.yaml
```

**Monorepo vs polyrepo for manifests**: A single manifests repository is simpler to manage and provides a holistic view of the entire platform. Separate repositories per service provide stronger access control and independent release cycles. The choice depends on organisational size and trust model.

---

### Q5. How do you handle secrets in GitOps?

**Answer:**

Secrets are the most challenging aspect of GitOps because Git repositories should not contain plaintext sensitive data, yet the desired state of the system includes secrets that applications need at runtime.

**Sealed Secrets** encrypts Kubernetes Secrets using a cluster-specific key so they can be safely stored in Git. The SealedSecret controller in the cluster decrypts them at deployment time.

```bash
# Encrypt a secret
kubeseal --format yaml < secret.yaml > sealed-secret.yaml
```

The sealed secret can be committed to Git. Only the cluster with the corresponding private key can decrypt it.

**External Secrets Operator** synchronises secrets from external managers (Vault, AWS Secrets Manager, Azure Key Vault) into Kubernetes Secrets. The GitOps repository contains ExternalSecret resources that reference the external source, not the secret values themselves.

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: db-credentials
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: vault
    kind: ClusterSecretStore
  target:
    name: db-credentials
  data:
    - secretKey: password
      remoteRef:
        key: secret/data/production/database
        property: password
```

**SOPS (Mozilla)** encrypts specific values within YAML files. The encrypted file can be stored in Git, and the GitOps tool decrypts it during application. Flux has native SOPS integration.

| Approach | Complexity | External Dependency | GitOps Native |
|---|---|---|---|
| Sealed Secrets | Low | Controller in cluster | Yes |
| External Secrets | Medium | External secrets manager | Yes |
| SOPS | Low | KMS key | Yes (Flux native) |
| Vault Agent | High | Vault cluster | Partially |

The recommended approach for most organisations is External Secrets Operator with a cloud-native secrets manager (AWS Secrets Manager or HashiCorp Vault). This provides centralised secret management, automatic rotation, audit logging, and clean separation between secret storage and GitOps manifests.

---

### Q6. How do you implement promotion workflows in GitOps?

**Answer:**

Promotion workflows control how changes move from development through staging to production. In GitOps, promotion is typically implemented through Git operations on the manifests repository.

**Image tag update pattern**: CI builds a new container image and updates the image tag in the manifests repository. The update can target different environment directories.

```bash
# CI pipeline updates staging manifests
cd k8s-manifests/services/my-service/staging
kustomize edit set image my-service=registry.example.com/my-service:abc123
git commit -m "Deploy my-service abc123 to staging"
git push
```

After staging validation, a similar update is made to the production directory, either automatically or through a pull request:

```bash
# Promote to production
cd k8s-manifests/services/my-service/production
kustomize edit set image my-service=registry.example.com/my-service:abc123
git commit -m "Promote my-service abc123 to production"
git push
```

**Pull request promotion** requires a PR and approval to promote to production. This provides a review gate and audit trail.

**Automated promotion** with validation uses CI to automatically promote after staging tests pass. The CI pipeline deploys to staging, runs acceptance tests, and if they pass, updates the production manifests.

**ArgoCD Image Updater** automates image tag updates by monitoring container registries for new images matching a pattern and updating the manifests repository automatically.

**Flux Image Automation** provides similar capability with image policy and image update automation controllers.

The key principle is that promotion is a Git operation (commit, PR, merge) that produces an auditable record. The same image that was tested in staging is promoted to production, not rebuilt.

---

### Q7. How do you handle GitOps at scale with many services and clusters?

**Answer:**

Scaling GitOps to hundreds of services across multiple clusters requires patterns that manage complexity without sacrificing the benefits of Git-based operations.

**ApplicationSets (ArgoCD)** generate Applications from templates, reducing the manual effort of creating Application definitions for each service and environment. Generators can create applications from a directory structure, a Git repository list, or a cluster list.

**Cluster API and fleet management** tools manage multiple Kubernetes clusters. Each cluster runs its own GitOps operator, and a management cluster coordinates them. Rancher Fleet and ArgoCD with multiple cluster targets support this pattern.

**Hierarchical configuration** reduces duplication. Base configurations define shared settings (monitoring, networking, security policies), and service-specific overlays add only the differences. Kustomize bases and overlays, Helm library charts, and ArgoCD projects provide hierarchical organisation.

**Repository structure at scale** may use multiple manifests repositories:

```
platform-manifests/     # Infrastructure: ingress, monitoring, cert-manager
  clusters/
    staging/
    production/

team-alpha-manifests/   # Team Alpha's services
  services/
    service-a/
    service-b/

team-beta-manifests/    # Team Beta's services
  services/
    service-c/
    service-d/
```

**Sync waves and ordering** in ArgoCD control the order of resource creation. Infrastructure resources (namespaces, CRDs, RBAC) sync before application resources. This is configured through annotations:

```yaml
metadata:
  annotations:
    argocd.argoproj.io/sync-wave: "-1"  # Sync before default (0)
```

**Performance considerations** at scale include: configuring appropriate sync intervals (not too frequent, as each sync queries the Git repository and the Kubernetes API), using webhook-based triggers instead of polling, sharding ArgoCD across multiple instances, and monitoring GitOps operator resource consumption.

---

### Q8. What are the benefits and challenges of GitOps?

**Answer:**

GitOps provides significant benefits but also introduces challenges that must be addressed for successful adoption.

**Benefits:**

**Auditability**: Every change to the system is a Git commit with an author, timestamp, and description. This provides a complete audit trail that satisfies compliance requirements without additional tooling.

**Rollback**: Reverting a deployment is as simple as reverting a Git commit. The GitOps operator detects the revert and synchronises the cluster to the previous state. This is faster and more reliable than redeploying through a CI pipeline.

**Disaster recovery**: If a cluster is destroyed, it can be recreated by pointing a new GitOps operator at the same Git repository. The entire cluster state is reconstructed from Git.

**Developer experience**: Developers use familiar Git workflows (branches, PRs, reviews) for infrastructure and deployment changes. No new tools or workflows to learn for the deployment process.

**Drift detection and correction**: The GitOps operator continuously ensures that the cluster matches Git. Manual changes are automatically reverted, maintaining consistency.

**Challenges:**

**Secret management**: Secrets cannot be stored in plaintext in Git. Solutions (Sealed Secrets, External Secrets Operator, SOPS) add complexity.

**Debugging sync failures**: When the GitOps operator cannot sync (invalid manifests, resource conflicts, webhook validation failures), debugging can be less intuitive than CI pipeline failures. Good observability of the GitOps operator is essential.

**Multi-cluster coordination**: Deploying changes across multiple clusters in a specific order (staging before production) requires additional workflow tooling beyond basic GitOps.

**Learning curve**: Teams accustomed to imperative deployment scripts must adapt to declarative, Git-based workflows. Understanding Kustomize, Helm, and GitOps operator configuration adds to the learning burden.

**Manifest generation**: For complex applications, generating the correct Kubernetes manifests for each environment requires tooling (Kustomize, Helm, jsonnet) that adds a layer of abstraction.

---

### Q9. How do you implement GitOps for infrastructure (not just applications)?

**Answer:**

While GitOps is most commonly associated with Kubernetes application deployment, the same principles can be applied to infrastructure provisioning using tools like Terraform.

**Terraform GitOps** uses Git as the source of truth for infrastructure configuration and automated pipelines to apply changes. Tools like Atlantis, Spacelift, and env0 implement this pattern.

**Atlantis workflow**: Developers create a PR with Terraform changes. Atlantis automatically runs `terraform plan` and posts the output as a PR comment. After review and approval, a comment (`atlantis apply`) triggers `terraform apply`. The entire workflow happens through Git operations.

```
Developer creates PR --> Atlantis runs plan --> Posts plan as comment
Reviewer approves --> Developer comments "atlantis apply" --> Atlantis applies
```

**Crossplane** brings Terraform-like infrastructure provisioning into Kubernetes using custom resources. Infrastructure (databases, queues, storage) is defined as Kubernetes resources and managed by the same GitOps operators (ArgoCD, Flux) that manage applications.

```yaml
# Crossplane: provision an RDS instance through Kubernetes
apiVersion: database.aws.crossplane.io/v1beta1
kind: RDSInstance
metadata:
  name: production-db
spec:
  forProvider:
    region: eu-west-1
    dbInstanceClass: db.r5.large
    engine: postgres
    engineVersion: "16"
    masterUsername: admin
  writeConnectionSecretToRef:
    name: db-credentials
    namespace: production
```

**Benefits of infrastructure GitOps**: The same review, audit, and rollback capabilities that GitOps provides for applications extend to infrastructure. Infrastructure changes go through PR review, are automatically planned and validated, and can be rolled back through Git revert.

**Challenges**: Infrastructure changes are often slower and more consequential than application changes. A Terraform apply might take 20 minutes and create resources that are expensive or difficult to reverse. The feedback loop is longer than for application deployments, and the consequences of errors are often greater.

---

### Q10. How do you migrate from traditional CI/CD to GitOps?

**Answer:**

Migrating to GitOps from a traditional CI/CD deployment model is a gradual process that should be approached incrementally.

**Phase 1: Prepare the foundation**
- Ensure all Kubernetes manifests are version-controlled (not generated on-the-fly by CI scripts)
- Standardise on a manifest management tool (Kustomize or Helm)
- Separate application code repositories from manifest repositories
- Set up a manifest repository with a clear directory structure

**Phase 2: Install and configure the GitOps operator**
- Install ArgoCD or Flux in a non-production cluster
- Create Application definitions for a pilot service
- Run in manual sync mode (operator detects drift but does not auto-correct)
- Validate that the operator correctly represents the current state

**Phase 3: Enable automated sync for pilot services**
- Enable automated sync for the pilot service in staging
- Modify the CI pipeline to update manifests in Git rather than deploying directly
- Validate the end-to-end workflow: code merge triggers CI, CI updates manifests, GitOps operator deploys
- Monitor for sync failures and resolve issues

**Phase 4: Migrate remaining services**
- Migrate services in batches, starting with less critical services
- Update CI pipelines for each service to use the GitOps workflow
- Decommission direct-deploy CI steps as services migrate

**Phase 5: Enable advanced features**
- Enable drift detection and self-healing
- Implement automated promotion workflows
- Add secret management (Sealed Secrets or External Secrets Operator)
- Implement multi-cluster management if applicable

**Common pitfalls** during migration include trying to migrate all services at once, not investing in manifest repository structure upfront, neglecting secret management until it becomes a blocker, and maintaining parallel deployment paths (both CI/CD direct deploy and GitOps) indefinitely, which creates confusion.

The migration is successful when all services are deployed through GitOps, the CI pipeline's responsibility ends at building and publishing artefacts, and the manifests repository is the single source of truth for what runs in each environment.
