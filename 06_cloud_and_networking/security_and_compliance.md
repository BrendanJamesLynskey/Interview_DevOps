# Security and Compliance

## Overview

Security and compliance are integral to DevOps, not separate concerns. This file covers DevSecOps practices, compliance frameworks, and security automation for interview preparation.

---

### Q1. What is DevSecOps and how does it differ from traditional security?

**Answer:**

DevSecOps integrates security practices into every phase of the DevOps lifecycle, rather than treating security as a separate gate at the end. Traditional security operates as a checkpoint: code is developed, then reviewed by a security team before release. This creates bottlenecks and catches issues late when they are expensive to fix.

DevSecOps shifts security left by embedding automated security checks throughout the CI/CD pipeline. Developers receive security feedback within minutes of committing code, enabling them to fix issues before they reach production. Security teams focus on defining policies, maintaining tools, and handling complex security decisions rather than manually reviewing every change.

Key practices include SAST and DAST in CI pipelines, dependency vulnerability scanning on every build, container image scanning before registry push, infrastructure-as-code security scanning (Checkov, tfsec), secrets detection in pre-commit hooks and CI, and automated compliance policy enforcement through admission controllers.

The cultural shift is equally important. Developers take ownership of security for their services. Security teams provide tools, training, and consultation rather than gatekeeping. Security findings are tracked alongside bugs in the same issue tracker. Security metrics (vulnerability count, time to remediate) are visible to all teams.

---

### Q2. What are SAST and DAST, and how do they fit into CI/CD?

**Answer:**

**SAST (Static Application Security Testing)** analyses source code or compiled binaries for security vulnerabilities without executing the application. SAST tools identify issues like SQL injection, cross-site scripting (XSS), buffer overflows, insecure cryptography, and hardcoded credentials by scanning the code's syntax and data flow.

Tools: SonarQube, Semgrep, CodeQL (GitHub), Checkmarx, and Snyk Code.

SAST runs early in the CI pipeline (during or immediately after the build). It is fast, can analyse all code paths (including those not covered by tests), and provides specific line-of-code references for findings. The limitation is false positives: SAST may flag code as vulnerable when the actual runtime context makes exploitation impossible.

**DAST (Dynamic Application Security Testing)** tests the running application by sending crafted HTTP requests and analysing responses for vulnerabilities. DAST simulates real attacks against the application's exposed interfaces.

Tools: OWASP ZAP, Burp Suite, Nuclei, and Invicti.

DAST runs later in the pipeline, after the application is deployed to a test environment. It finds runtime vulnerabilities that SAST cannot detect (misconfigured headers, authentication bypasses, CORS issues) but only tests the code paths it can reach through the API surface.

**Combined approach**: SAST and DAST are complementary. SAST catches code-level vulnerabilities early and fast. DAST catches runtime and configuration vulnerabilities in a realistic environment. A mature DevSecOps pipeline includes both.

```yaml
# CI pipeline with SAST and DAST
jobs:
  sast:
    runs-on: ubuntu-latest
    steps:
      - run: semgrep --config=auto --error .
      - run: snyk code test

  dast:
    needs: deploy-staging
    runs-on: ubuntu-latest
    steps:
      - run: |
          docker run -t zaproxy/zap-stable zap-api-scan.py \
            -t https://staging.example.com/openapi.json \
            -f openapi -r report.html
```

---

### Q3. How do you implement secrets management across the organisation?

**Answer:**

Secrets management ensures that sensitive credentials (API keys, database passwords, certificates, tokens) are stored securely, accessed only by authorised entities, rotated regularly, and audited comprehensively.

**Centralised secrets management** using tools like HashiCorp Vault, AWS Secrets Manager, or Azure Key Vault provides a single source of truth for all secrets. Benefits include centralised access control, audit logging, automatic rotation, and encryption at rest.

**Vault** is the most feature-rich option, providing dynamic secrets (generated on demand with automatic expiration), PKI certificate management, encryption as a service, and identity-based access through multiple authentication methods.

```bash
# Store a secret in Vault
vault kv put secret/production/database password="s3cur3p@ss"

# Read a secret from Vault
vault kv get secret/production/database

# Generate dynamic database credentials (auto-expire)
vault read database/creds/readonly
```

**Integration patterns**:
- CI/CD pipelines authenticate to Vault using OIDC or AppRole and retrieve secrets at build time
- Kubernetes pods use External Secrets Operator or Vault Agent Injector to receive secrets
- Applications use Vault SDK to retrieve secrets at startup
- Terraform uses Vault provider to read secrets during provisioning

**Secret rotation** should be automated. Vault and AWS Secrets Manager support automatic rotation for database credentials, API keys, and certificates. The rotation process generates new credentials, updates the secrets store, and ensures applications pick up the new credentials without downtime.

**Access control** follows the principle of least privilege. Each application, CI pipeline, and engineer has access to only the secrets they need. Access is logged and auditable.

---

### Q4. How do you handle compliance in a DevOps environment?

**Answer:**

Compliance in a DevOps environment requires translating regulatory requirements into automated controls that are embedded in the delivery pipeline. This approach is sometimes called "compliance as code."

**Common compliance frameworks**: SOC 2 (security, availability, processing integrity), PCI DSS (payment card data), HIPAA (healthcare data), GDPR (personal data protection), and ISO 27001 (information security management).

**Automated compliance controls**:

| Requirement | Automated Control |
|---|---|
| Separation of duties | PR approval required, different person deploys |
| Change management | Git history provides complete change log |
| Access control | IAM policies enforced via Terraform |
| Encryption at rest | Policy-as-code (OPA) requires encryption |
| Vulnerability management | Automated scanning in CI pipeline |
| Audit logging | CloudTrail, Kubernetes audit logs, pipeline logs |
| Configuration management | IaC ensures consistent configuration |

**Policy-as-code** tools enforce compliance automatically:

```rego
# OPA policy: require encryption on S3 buckets
deny[msg] {
  resource := input.resource.aws_s3_bucket[name]
  not resource.server_side_encryption_configuration
  msg := sprintf("S3 bucket '%s' must have encryption enabled", [name])
}
```

**Continuous compliance monitoring** uses tools like AWS Config, Azure Policy, and GCP Security Command Center to continuously evaluate resource compliance. Non-compliant resources are flagged, and automated remediation can correct some violations.

**Evidence generation**: Automated pipelines produce compliance evidence as a byproduct. Git commits prove who made changes and when. Pipeline logs prove that security scans passed. IAM policies prove access control. This evidence is more reliable and comprehensive than manual documentation.

---

### Q5. What is supply chain security for software?

**Answer:**

Software supply chain security protects the integrity of software from source code through build to deployment. Supply chain attacks target the tools, dependencies, and processes used to build software rather than the software itself.

**Attack vectors**: Compromised open-source dependencies (malicious code in npm/PyPI packages), compromised build pipelines (injecting malicious code during CI), compromised container base images (malware in Docker Hub images), and compromised developer accounts (pushing malicious commits).

**Mitigation practices**:

**Dependency management**: Pin all dependency versions (lockfiles). Use private registries that mirror approved packages. Scan dependencies for known vulnerabilities (Snyk, Dependabot). Review dependency updates before merging.

**Build integrity**: Sign build artefacts (Sigstore/Cosign). Generate provenance attestations (SLSA). Use reproducible builds where possible. Restrict who can modify build pipelines.

**Image security**: Use approved base images from a curated internal registry. Scan images for vulnerabilities. Sign images and enforce signature verification at deployment.

**SBOM (Software Bill of Materials)**: Generate machine-readable inventories of all components in every artefact. When a new vulnerability is disclosed, SBOMs enable rapid identification of affected artefacts.

**SLSA framework** defines levels of supply chain assurance:
- Level 1: Documented build process
- Level 2: Signed provenance generated by a hosted build service
- Level 3: Hardened build platform with non-falsifiable provenance
- Level 4: Hermetic, reproducible builds with two-party review

---

### Q6. How do you secure CI/CD pipelines?

**Answer:**

CI/CD pipelines are a high-value target for attackers because they have access to production credentials, source code, and deployment mechanisms. A compromised pipeline can deploy malicious code to production.

**Pipeline security practices**:

**Credential management**: Use short-lived credentials (OIDC tokens) instead of long-lived secrets. Store secrets in a dedicated secrets manager, not in pipeline configuration. Rotate credentials regularly.

**Access control**: Restrict who can modify pipeline definitions (branch protection rules). Restrict who can trigger pipelines (required reviewers). Use separate credentials for different environments.

**Build isolation**: Run builds in ephemeral, isolated environments. Do not reuse build environments between runs. Use containerised build agents with minimal base images.

**Artefact integrity**: Sign all build artefacts. Verify signatures before deployment. Use content-addressable storage to ensure artefacts are not tampered with.

**Audit and monitoring**: Log all pipeline executions with full context (who triggered, what was built, what was deployed). Alert on unusual pipeline activity (runs at unusual times, deploying to unusual environments, modified pipeline definitions).

**Dependency security**: Pin all action/step versions in pipeline definitions. Do not use `@latest` or `@main` for third-party actions. Review and audit third-party pipeline components.

```yaml
# Secure: pinned to specific commit SHA
- uses: actions/checkout@b4ffde65f46336ab88eb53be808477a3936bae11

# Insecure: mutable tag that could change
- uses: actions/checkout@v4
```

---

### Q7. How do you implement network security controls in a cloud environment?

**Answer:**

Network security in the cloud uses multiple layers of controls to restrict and monitor network traffic.

**VPC-level controls**: Subnet isolation (public, private, data tiers), route tables (control traffic flow between subnets), NAT gateways (provide outbound internet access without inbound exposure), and VPC peering/Transit Gateway (controlled inter-VPC communication).

**Security groups**: Stateful firewalls at the instance level. Best practice is to reference other security groups rather than IP ranges, creating dynamic rules that adapt as instances change.

**Network ACLs**: Stateless firewalls at the subnet level. Use as a coarse-grained backup to security groups, blocking known malicious IP ranges or restricting cross-subnet traffic.

**Web Application Firewall (WAF)**: Filters HTTP traffic based on rules. Protects against OWASP Top 10 vulnerabilities, bot traffic, and rate-limit abuse. AWS WAF, Cloudflare, and ModSecurity are common options.

**VPC Flow Logs**: Record network traffic metadata (source, destination, port, action) for auditing and anomaly detection. Flow logs can be analysed with Athena (AWS), BigQuery (GCP), or a SIEM platform.

**Private endpoints**: Access cloud services (S3, DynamoDB, SQS) through private VPC endpoints rather than the public internet. This keeps traffic within the cloud provider's network and eliminates the need for NAT gateways for service access.

**DNS security**: Use Route 53 Resolver DNS Firewall to block DNS queries to known malicious domains. This prevents compromised instances from communicating with command-and-control servers.

---

### Q8. What is shift-left security and how do you implement it?

**Answer:**

Shift-left security moves security practices earlier in the development lifecycle, catching vulnerabilities when they are cheapest to fix. The term comes from visualising the SDLC as a left-to-right flow, where shifting security left means moving it closer to the development phase.

**Pre-commit**: Developers run security checks locally before committing. Git pre-commit hooks run secret detection (gitleaks), linting (security-focused linting rules), and basic SAST. IDE plugins provide real-time security feedback as code is written.

**Pull request**: CI pipeline runs comprehensive security checks. SAST scans the full codebase. Dependency scanning checks for vulnerable libraries. Container image scanning checks base images. IaC scanning validates infrastructure security. Results are posted as PR comments for the developer to review.

**Build**: Security scanning of built artefacts. Container image scanning of the final image. SBOM generation for the artefact. Signing of the artefact for supply chain integrity.

**Deploy**: Admission controllers verify image signatures. Policy engines enforce deployment constraints (no privileged containers, no public endpoints without WAF). DAST runs against the deployed application in staging.

**Runtime**: Runtime security monitoring (Falco) detects anomalous behaviour. Continuous image scanning detects newly disclosed vulnerabilities. Compliance monitoring detects configuration drift.

The key to successful shift-left security is automation and developer experience. If security tools are slow, produce many false positives, or require specialised knowledge to interpret, developers will bypass them. Security tools should be fast, accurate, and integrated into the existing developer workflow.

---

### Q9. How do you manage access to production environments securely?

**Answer:**

Production access control balances the need for engineers to debug and resolve production issues with the security requirement to limit who can access sensitive data and systems.

**Just-in-time (JIT) access** grants temporary, audited access to production when needed. Engineers request access through a portal, specifying the reason and duration. Approval (manual or automated based on role) grants temporary credentials that automatically expire.

**Break-glass procedures** provide emergency access when normal approval processes are too slow (during a critical incident). Break-glass access is available immediately but generates high-priority alerts and requires post-incident justification.

**Bastion hosts / session managers** provide a controlled entry point for SSH access. AWS Systems Manager Session Manager provides audited, IAM-authenticated shell access without SSH keys or open ports. All sessions are logged for audit.

**Read-only by default**: Most production access should be read-only (viewing logs, metrics, dashboards). Write access (modifying configuration, running queries, deploying) requires elevated permissions with additional approval.

**Kubernetes access**: Use RBAC to provide namespace-scoped access. Developers might have full access to their service's namespace and read-only access to shared namespaces. Cluster-admin access is restricted to a small number of platform engineers.

**Audit everything**: All production access must be logged with who accessed what, when, and what actions were taken. Regular access reviews verify that access levels remain appropriate.

---

### Q10. What are the key security considerations for container orchestration?

**Answer:**

Container orchestration platforms like Kubernetes have a large attack surface that requires systematic security practices.

**Cluster hardening**: Disable anonymous API access. Enable audit logging. Encrypt etcd at rest. Use a private API server endpoint. Follow the CIS Kubernetes Benchmark for comprehensive hardening guidelines. Use container-optimised OS (Bottlerocket, Talos) for worker nodes.

**Workload security**: Run containers as non-root. Use read-only root filesystems. Drop all Linux capabilities. Apply restricted Pod Security Standards. Set resource limits to prevent denial-of-service. Use security contexts to enforce these restrictions.

**Network security**: Implement default-deny Network Policies. Use service mesh mTLS for inter-service encryption. Restrict egress to known-good destinations. Use network policies to isolate sensitive workloads.

**Image security**: Scan all images for vulnerabilities. Use admission controllers to block vulnerable images. Sign images and verify signatures at deployment. Restrict image sources to approved registries.

**Secret management**: Encrypt Kubernetes secrets at rest. Use external secrets managers (Vault, AWS Secrets Manager). Never store secrets in Git (even base64-encoded). Rotate secrets regularly.

**Access control**: Implement RBAC with least-privilege principles. Use service accounts with minimal permissions. Audit RBAC configuration regularly. Disable automounting of service account tokens when not needed.

**Runtime security**: Deploy runtime security tools (Falco) to detect anomalous container behaviour. Monitor for shell access, unexpected network connections, and filesystem modifications. Alert on and investigate security events.
