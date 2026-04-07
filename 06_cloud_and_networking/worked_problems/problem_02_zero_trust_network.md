# Problem 02: Zero Trust Network

## Problem Statement

Your organisation is migrating from a traditional perimeter-based security model (VPN + firewall) to a zero-trust architecture. The environment includes 50 microservices on Kubernetes, 200 engineers, 3 cloud accounts (dev, staging, production), and regulatory requirements for audit logging. Design the zero-trust implementation plan.

---

## Worked Solution

### Step 1: Define Zero Trust Principles for the Organisation

1. No implicit trust based on network location
2. Every request is authenticated and authorised
3. All communication is encrypted
4. Access is least-privilege and just-in-time
5. All access is logged and monitored

### Step 2: Identity Layer

**Human identity**: Centralise on a single identity provider (Okta, Azure AD, Google Workspace). Enforce MFA for all users. Use OIDC/SAML federation for all services.

**Service identity**: Use Kubernetes service accounts with IRSA (AWS) or Workload Identity (GCP). Each service has a unique cryptographic identity. Service mesh provides mTLS certificates for service-to-service authentication.

**Machine identity**: CI/CD pipelines use OIDC federation (no stored credentials). Infrastructure automation uses short-lived IAM roles.

### Step 3: Network Layer

**Micro-segmentation in Kubernetes**:

```yaml
# Default deny all traffic in every namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
---
# Allow specific service-to-service communication
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-api-to-db
spec:
  podSelector:
    matchLabels:
      app: database
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: api-server
      ports:
        - port: 5432
```

**Service mesh (Istio)**: Deploy mTLS between all services. Authorisation policies restrict which services can communicate. All traffic is encrypted regardless of network location.

**VPC design**: Remove VPN dependency. Use AWS Systems Manager Session Manager for administrative access (no SSH, no VPN, full audit logging). Use private endpoints for AWS service access.

### Step 4: Application Layer

**API authentication**: All APIs require authentication (JWT tokens issued by the identity provider). No API is accessible without a valid token, even from within the cluster.

**Authorisation**: Use OPA (Open Policy Agent) for fine-grained authorisation decisions. Policies are version-controlled and enforced at the service mesh and application level.

```rego
# OPA policy: engineers can only access services owned by their team
allow {
  input.method == "GET"
  input.user.team == input.resource.owner_team
}

allow {
  input.method == "POST"
  input.user.team == input.resource.owner_team
  input.user.role == "admin"
}
```

### Step 5: Access Management

**Just-in-time access**: Production access is not permanently granted. Engineers request access through a portal, specifying reason and duration. Access is automatically revoked after the approved period.

**Break-glass access**: Emergency access for incidents. Immediately granted but triggers alerts and requires post-incident review.

**Access tiers**:

| Tier | Access Level | Approval | Duration |
|---|---|---|---|
| 1 | Read-only logs and metrics | Automatic | 8 hours |
| 2 | Read-only database queries | Peer approval | 4 hours |
| 3 | Write access (deployments) | Manager approval | 2 hours |
| 4 | Admin access (infrastructure) | VP approval | 1 hour |

### Step 6: Monitoring and Audit

- All API calls logged with caller identity, resource accessed, and action taken
- All SSH/console sessions recorded
- All Kubernetes API calls captured in audit logs
- Anomaly detection on access patterns (access at unusual times, unusual resources, unusual volume)
- Monthly access reviews to verify permissions are appropriate

### Step 7: Migration Plan

**Phase 1 (Months 1-3)**: Deploy service mesh with mTLS in permissive mode. Implement SSO for all internal tools. Deploy Network Policies in audit mode.

**Phase 2 (Months 4-6)**: Switch mTLS to strict mode. Enforce Network Policies. Implement JIT access for production.

**Phase 3 (Months 7-9)**: Deploy authorisation policies. Remove VPN dependency. Implement anomaly detection.

**Phase 4 (Months 10-12)**: Complete audit. Remove legacy perimeter controls. Continuous improvement.
