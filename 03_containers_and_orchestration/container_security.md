# Container Security

## Overview

Container security spans the entire lifecycle from image building to runtime operations. This file covers security practices for containers and orchestration platforms that are frequently discussed in DevOps interviews.

---

### Q1. What are the key security concerns with containers?

**Answer:**

Container security encompasses multiple layers, each with distinct concerns and mitigations. Understanding these layers is essential for designing secure containerised systems.

**Image security** is the foundation. Container images may contain vulnerable OS packages, outdated application dependencies, embedded secrets, or malicious code. Every image in the supply chain (base images, build tools, application dependencies) is a potential attack vector. Mitigation includes scanning images for vulnerabilities, using minimal base images, pinning image versions by digest, and signing images to verify provenance.

**Runtime security** concerns the behaviour of running containers. A compromised container might attempt privilege escalation, access the host filesystem, communicate with unexpected network endpoints, or execute malicious processes. Mitigation includes running containers as non-root, using read-only filesystems, applying seccomp profiles to restrict system calls, and using AppArmor or SELinux for mandatory access control.

**Orchestration security** in Kubernetes includes API server authentication and authorisation, RBAC misconfiguration, exposed dashboards, insecure service accounts, and unencrypted secrets. Mitigation includes enabling RBAC, using network policies, encrypting secrets at rest, and following CIS Kubernetes benchmarks.

**Network security** concerns lateral movement between containers. By default, all pods in a Kubernetes cluster can communicate with each other. An attacker who compromises one pod can potentially reach any other pod. Mitigation includes network policies, service mesh mTLS, and network segmentation.

**Supply chain security** addresses the integrity of the entire build and deployment pipeline. A compromised CI pipeline could inject malicious code into container images. Mitigation includes signing images (Sigstore/Cosign), verifying signatures before deployment (admission controllers), generating and verifying SBOMs (Software Bill of Materials), and securing the CI/CD pipeline itself.

---

### Q2. How do you implement container image scanning in a pipeline?

**Answer:**

Container image scanning identifies known vulnerabilities in the OS packages and application dependencies within a Docker image. Effective scanning requires integration at multiple points in the lifecycle.

**CI pipeline scanning** catches vulnerabilities before images reach the registry. The scan runs after the Docker build step and before the push step. Images with critical or high-severity vulnerabilities fail the pipeline.

```yaml
# GitHub Actions image scanning
- name: Build image
  run: docker build -t myapp:${{ github.sha }} .

- name: Scan image
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: myapp:${{ github.sha }}
    format: table
    exit-code: 1
    severity: CRITICAL,HIGH

- name: Push image
  if: success()
  run: docker push registry.example.com/myapp:${{ github.sha }}
```

**Registry scanning** continuously scans stored images for newly disclosed vulnerabilities. A vulnerability that did not exist when the image was built might be disclosed later. Registries like Harbor, ECR, and GCR provide built-in continuous scanning.

**Admission controller scanning** provides a last line of defence by scanning images at deployment time. Tools like Kyverno, OPA Gatekeeper, and Anchore can block the deployment of unscanned or vulnerable images.

**Scanning tools** comparison:

| Tool | Type | Strengths |
|---|---|---|
| Trivy | Open source | Fast, comprehensive, easy to use |
| Grype | Open source | Fast, good CLI experience |
| Snyk | Commercial | Developer-friendly, fix suggestions |
| Clair | Open source | Registry integration, API-driven |

**Handling findings** requires a clear process. Not every vulnerability requires immediate action. A vulnerability in a library that the application does not use, or a vulnerability that requires local access to exploit in a container with no shell, may be lower priority. Teams should triage findings based on severity, exploitability, and application context. Critical findings should block deployment; lower-severity findings should be tracked and remediated on a schedule.

---

### Q3. What are Kubernetes Network Policies and how do they work?

**Answer:**

Network Policies are Kubernetes resources that control traffic flow between pods. By default, Kubernetes allows all pods to communicate with all other pods. Network Policies implement a firewall at the pod level, restricting traffic based on pod labels, namespaces, and IP ranges.

```yaml
# Allow only frontend pods to access the API pods
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-allow-frontend
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: api-server
  policyTypes:
    - Ingress
    - Egress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
        - namespaceSelector:
            matchLabels:
              env: production
      ports:
        - protocol: TCP
          port: 8080
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: database
      ports:
        - protocol: TCP
          port: 5432
    - to:  # Allow DNS
        - namespaceSelector: {}
      ports:
        - protocol: UDP
          port: 53
```

**Important behaviours:**
- If no Network Policy selects a pod, all traffic is allowed (default allow)
- If any Network Policy selects a pod, only traffic explicitly allowed by a policy is permitted (default deny for selected pods)
- Network Policies are additive: if multiple policies select a pod, the union of their rules applies

**Default deny policies** are a recommended baseline. Start by denying all traffic in a namespace, then add specific allow rules:

```yaml
# Default deny all ingress and egress in the namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

**Prerequisites**: Network Policies require a CNI plugin that supports them. Calico, Cilium, and Weave Net support Network Policies. The default kubenet plugin does not. Before implementing Network Policies, verify that your cluster's CNI plugin supports them.

**Best practices** include starting with default-deny in all namespaces, allowing only necessary traffic, including DNS egress in every policy (otherwise pods cannot resolve service names), and testing policies in a staging environment before applying to production.

---

### Q4. How do you implement pod security in Kubernetes?

**Answer:**

Pod security controls restrict what pods can do, limiting the potential impact of a container compromise. Kubernetes provides Pod Security Standards and admission controllers to enforce these restrictions.

**Pod Security Standards** define three levels:
- **Privileged**: no restrictions (for system-level workloads)
- **Baseline**: prevents known privilege escalations (recommended minimum)
- **Restricted**: heavily restricted, following security best practices

**Pod Security Admission** (replacing the deprecated PodSecurityPolicy) enforces these standards at the namespace level:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

**Security context** settings at the pod and container level implement specific restrictions:

```yaml
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 1000
    fsGroup: 1000
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: app
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
      volumeMounts:
        - name: tmp
          mountPath: /tmp
  volumes:
    - name: tmp
      emptyDir: {}
```

This configuration: runs the container as a non-root user (UID 1000), prevents privilege escalation, makes the root filesystem read-only (with a writable tmpfs for temporary files), drops all Linux capabilities, and applies the default seccomp profile to restrict system calls.

**Admission controllers** like Kyverno and OPA Gatekeeper provide more granular policy enforcement. They can enforce policies like requiring specific labels, blocking images from untrusted registries, requiring resource limits, and preventing use of host networking.

---

### Q5. What is a service mesh and how does it improve container security?

**Answer:**

A service mesh is a dedicated infrastructure layer that handles service-to-service communication. It is typically implemented as a set of sidecar proxies deployed alongside each application container. Popular service meshes include Istio, Linkerd, and Consul Connect.

From a security perspective, a service mesh provides several capabilities that are difficult to implement at the application level.

**Mutual TLS (mTLS)** encrypts all traffic between services and authenticates both ends of the connection. Without a service mesh, implementing mTLS requires each service to manage its own certificates, which is operationally burdensome. The service mesh handles certificate issuance, rotation, and verification transparently.

**Authorisation policies** control which services can communicate with each other. Unlike Network Policies (which operate at the network layer), service mesh policies operate at the application layer, enabling rules based on HTTP methods, paths, and headers.

```yaml
# Istio AuthorizationPolicy
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: api-policy
  namespace: production
spec:
  selector:
    matchLabels:
      app: api-server
  rules:
    - from:
        - source:
            principals: ["cluster.local/ns/production/sa/frontend"]
      to:
        - operation:
            methods: ["GET", "POST"]
            paths: ["/api/v1/*"]
```

**Traffic observability** provided by the service mesh reveals communication patterns, including unexpected connections that might indicate a compromised service. Distributed tracing, metrics, and access logs are captured by the sidecar proxy without application code changes.

**Rate limiting and circuit breaking** protect services from abuse and cascading failures. The service mesh can limit the request rate from any source and automatically stop sending traffic to unhealthy services.

The trade-off is complexity. A service mesh adds operational overhead (managing the mesh control plane, sidecar injection, certificate management) and resource overhead (each sidecar proxy consumes CPU and memory). For small deployments, the overhead may not be justified. For large deployments with strict security requirements, the benefits typically outweigh the costs.

---

### Q6. How do you manage secrets securely in a containerised environment?

**Answer:**

Secrets management in containerised environments requires protecting sensitive data throughout its lifecycle: storage, transmission, and consumption.

**Never embed secrets in images**. Secrets placed in a Dockerfile (even if deleted in a later layer) persist in the image layers and can be extracted. Use Docker BuildKit secret mounts for build-time secrets:

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.12-slim
RUN --mount=type=secret,id=pip_conf,target=/etc/pip.conf \
    pip install -r requirements.txt
```

**Use external secrets managers** for runtime secrets. HashiCorp Vault, AWS Secrets Manager, and Azure Key Vault provide centralised, audited, access-controlled secret storage. Applications authenticate to the secrets manager and retrieve secrets at startup or on demand.

**Kubernetes secrets integration** options:

| Approach | Mechanism | GitOps Compatible |
|---|---|---|
| External Secrets Operator | Syncs from external manager to K8s Secret | Yes |
| Sealed Secrets | Encrypts K8s Secrets for Git storage | Yes |
| Vault Agent Injector | Sidecar injects secrets into pod | Partially |
| CSI Secrets Store | Mounts secrets as volumes | Yes |
| SOPS | Encrypts values in YAML files | Yes |

**Secret rotation** should be automated to limit the impact of credential compromise. Vault supports dynamic secrets that are generated on demand and automatically expire. AWS Secrets Manager supports automatic rotation with Lambda functions.

**Environment variable risks**: While environment variables are a common mechanism for passing secrets to containers, they have security concerns. Environment variables appear in process listings, crash dumps, and debug logs. For sensitive secrets, prefer file-based injection (mounted volumes) over environment variables.

**Audit and monitoring**: All secret access should be logged and monitored. Alert on unusual access patterns (a service accessing secrets it normally does not use, access from unexpected IP addresses, or a spike in secret retrieval requests).

---

### Q7. What is container runtime security and how do you implement it?

**Answer:**

Container runtime security monitors and enforces security policies on running containers. While image scanning catches known vulnerabilities before deployment, runtime security detects exploitation attempts and unexpected behaviour in production.

**System call filtering** using seccomp profiles restricts the system calls a container can make. Most applications need only a fraction of the hundreds of available Linux system calls. By blocking unnecessary system calls, you reduce the attack surface.

```json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "architectures": ["SCMP_ARCH_X86_64"],
  "syscalls": [
    {
      "names": ["read", "write", "open", "close", "stat", "fstat",
                "mmap", "mprotect", "brk", "ioctl", "socket",
                "connect", "accept", "bind", "listen"],
      "action": "SCMP_ACT_ALLOW"
    }
  ]
}
```

**Runtime detection tools** like Falco (CNCF) monitor container behaviour and alert on anomalies:
- Shell execution inside a container
- Unexpected network connections
- Filesystem writes to sensitive paths
- Privilege escalation attempts
- Binary execution not in the original image

```yaml
# Falco rule: detect shell in container
- rule: Terminal shell in container
  desc: Detect a shell being spawned inside a container
  condition: >
    spawned_process and container and
    proc.name in (bash, sh, zsh, dash)
  output: >
    Shell spawned in container
    (user=%user.name container=%container.name shell=%proc.name)
  priority: WARNING
```

**Read-only filesystems** prevent attackers from modifying application binaries, writing malware, or installing tools. Combined with a writable tmpfs for temporary files, this significantly limits what a compromised container can do.

**Resource limits** prevent denial-of-service attacks where a compromised container consumes all available CPU, memory, or disk on the node. Kubernetes resource limits and LimitRange policies enforce per-container and per-namespace resource constraints.

**Network monitoring** at runtime detects unexpected communication patterns. A container that suddenly starts connecting to external IP addresses or communicating with pods it normally does not contact may be compromised.

---

### Q8. How do you implement supply chain security for container images?

**Answer:**

Supply chain security ensures the integrity and provenance of container images from source code to production deployment. The goal is to verify that the image running in production was built from the expected source code, by an authorised pipeline, without tampering.

**Image signing** cryptographically signs container images so that their provenance and integrity can be verified. Sigstore/Cosign has become the industry standard for container image signing.

```bash
# Sign an image with Cosign
cosign sign --key cosign.key registry.example.com/myapp:v1.2.3

# Verify an image signature
cosign verify --key cosign.pub registry.example.com/myapp:v1.2.3
```

**Admission controllers** enforce signature verification at deployment time. Kyverno and OPA Gatekeeper can reject pods that reference unsigned or invalidly signed images.

```yaml
# Kyverno policy: require signed images
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: verify-image-signature
spec:
  rules:
    - name: verify-signature
      match:
        resources:
          kinds: ["Pod"]
      verifyImages:
        - imageReferences: ["registry.example.com/*"]
          attestors:
            - entries:
                - keys:
                    publicKeys: |-
                      -----BEGIN PUBLIC KEY-----
                      ...
                      -----END PUBLIC KEY-----
```

**SBOM (Software Bill of Materials)** generation creates a machine-readable inventory of all components in an image. Tools like Syft generate SBOMs in standard formats (SPDX, CycloneDX). SBOMs enable rapid response when a new vulnerability is disclosed: you can quickly identify which images contain the affected component.

**SLSA (Supply-chain Levels for Software Artifacts)** is a framework for supply chain integrity. It defines levels of assurance from L1 (documented build process) to L4 (hermetic, reproducible builds with two-party review). Achieving higher SLSA levels requires build provenance attestation, hermetic builds, and source verification.

**Base image management** controls the foundation of your image supply chain. Maintain a curated set of approved base images that are regularly scanned and updated. Restrict developers to using approved base images through admission policies.

---

### Q9. What are the security implications of container orchestration at scale?

**Answer:**

Operating containers at scale introduces security challenges that do not exist in single-host deployments. Kubernetes clusters, in particular, have a large attack surface that requires systematic security practices.

**API server security** is paramount because the API server is the gateway to the entire cluster. Security measures include enabling authentication (OIDC, certificates), authorising with RBAC, enabling audit logging, restricting network access to the API server, and disabling anonymous access.

**etcd security** is critical because etcd contains all cluster state, including secrets. etcd should be encrypted at rest, accessed only by the API server (not directly by other components or users), backed up regularly and stored securely, and run on dedicated nodes in production.

**Node security** includes keeping the node OS patched, running CIS benchmark checks, enabling security modules (AppArmor, SELinux), restricting access to the kubelet API, and using container-optimised operating systems (Bottlerocket, Talos, Flatcar).

**Multi-tenancy** in shared clusters requires strong isolation between tenants. Namespaces provide logical separation but not security isolation. Additional measures include network policies (prevent cross-tenant communication), resource quotas (prevent noisy neighbour problems), RBAC (prevent cross-tenant access), and pod security standards (prevent privilege escalation).

**Cluster upgrades** must be performed regularly to receive security patches. Kubernetes releases security patches for the current and two previous minor versions. Running an unsupported version means no security fixes. Upgrade procedures should be automated and tested to reduce the risk and effort of keeping clusters current.

---

### Q10. How do you implement a zero-trust security model for containers?

**Answer:**

Zero-trust security assumes that no network, user, or service is inherently trustworthy. Every request must be authenticated, authorised, and encrypted, regardless of its origin. Implementing zero-trust for containerised environments requires changes across multiple layers.

**Identity-based access** replaces network-based trust. Instead of trusting traffic because it comes from an internal network, every service has a cryptographic identity (mTLS certificate) that is verified on every request. Service meshes (Istio, Linkerd) provide this capability transparently.

**Least-privilege access** grants each service the minimum permissions needed. Kubernetes RBAC restricts API access. Network policies restrict network access. Service mesh authorisation policies restrict service-to-service access. IAM roles restrict cloud resource access.

**Encryption everywhere** means encrypting all traffic, not just traffic crossing network boundaries. mTLS between services, encryption at rest for persistent data, and encrypted communication with external services should be the default, not the exception.

**Continuous verification** means that trust is not granted once and assumed forever. Short-lived credentials (OIDC tokens, short-lived certificates) require frequent re-authentication. Runtime security tools continuously monitor container behaviour for anomalies.

**Micro-segmentation** divides the network into small segments with strict access controls between them. In Kubernetes, this is achieved through network policies that restrict pod-to-pod communication to only the necessary paths.

Implementing zero-trust is an incremental process. Start with mTLS between services, then add authorisation policies, then implement runtime monitoring, and continuously tighten access controls based on observed traffic patterns. The goal is to reduce the blast radius of any single compromise by ensuring that a compromised service cannot easily move laterally through the environment.
