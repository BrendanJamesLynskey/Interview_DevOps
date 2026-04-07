# Networking for DevOps

## Overview

Networking fundamentals are essential for DevOps engineers who design, deploy, and troubleshoot distributed systems. This file covers cloud networking, DNS, load balancing, and network security concepts for interview preparation.

---

### Q1. How do VPCs work and how do you design a VPC architecture?

**Answer:**

A Virtual Private Cloud (VPC) is a logically isolated network within a cloud provider's infrastructure. VPCs provide the networking foundation for cloud resources, controlling IP addressing, routing, and network security.

A well-designed VPC architecture includes multiple subnet tiers across multiple availability zones:

**Public subnets** have a route to an Internet Gateway and host resources that need direct internet access (load balancers, NAT gateways, bastion hosts). Resources in public subnets can have public IP addresses.

**Private subnets** have no direct internet route. Resources in private subnets (application servers, databases) access the internet through a NAT Gateway in a public subnet. This prevents inbound connections from the internet while allowing outbound connections for updates and API calls.

```hcl
# VPC design with Terraform
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

# Public subnets (one per AZ)
resource "aws_subnet" "public" {
  count             = 3
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet("10.0.0.0/16", 8, count.index)       # 10.0.0.0/24, 10.0.1.0/24, 10.0.2.0/24
  availability_zone = data.aws_availability_zones.available.names[count.index]
}

# Private subnets (one per AZ)
resource "aws_subnet" "private" {
  count             = 3
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet("10.0.0.0/16", 8, count.index + 10)  # 10.0.10.0/24, 10.0.11.0/24, 10.0.12.0/24
  availability_zone = data.aws_availability_zones.available.names[count.index]
}

# Data subnets (one per AZ, for databases)
resource "aws_subnet" "data" {
  count             = 3
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet("10.0.0.0/16", 8, count.index + 20)  # 10.0.20.0/24, 10.0.21.0/24, 10.0.22.0/24
  availability_zone = data.aws_availability_zones.available.names[count.index]
}
```

**Security groups** act as stateful firewalls at the instance/ENI level. They allow specifying inbound and outbound rules based on protocol, port, and source/destination (IP range or another security group).

**Network ACLs** act as stateless firewalls at the subnet level. They provide an additional layer of security, typically used as a coarse-grained backup to security groups.

---

### Q2. How does DNS work and why is it important for DevOps?

**Answer:**

The Domain Name System (DNS) translates human-readable domain names into IP addresses. For DevOps, DNS is critical for service discovery, traffic routing, failover, and load distribution.

**DNS resolution flow**: Client queries a recursive resolver (typically provided by the ISP or a service like CloudFlare 1.1.1.1). The resolver queries root servers, then TLD servers (.com), then authoritative servers for the domain, and returns the IP address to the client. Results are cached at each level based on TTL (Time To Live).

**DNS record types relevant to DevOps**:
- **A record**: Maps a name to an IPv4 address
- **AAAA record**: Maps a name to an IPv6 address
- **CNAME record**: Maps a name to another name (alias)
- **TXT record**: Stores text data (used for verification, SPF, DKIM)
- **SRV record**: Specifies host and port for services
- **Alias/ANAME**: Cloud-specific records that resolve at the DNS level (AWS Route 53 Alias)

**DNS for traffic management**: Route 53 (AWS), Cloud DNS (GCP), and Azure DNS support weighted routing (distribute traffic by percentage), latency-based routing (route to the closest region), geolocation routing (route based on user location), and failover routing (route to a backup when the primary fails health checks).

**DNS and deployment**: TTL values affect deployment speed. A high TTL (24 hours) means DNS changes propagate slowly. A low TTL (60 seconds) means faster propagation but more DNS queries. Before a migration or failover, reduce the TTL in advance so that the actual switch is effective quickly.

**DNS debugging**:
```bash
# Query DNS records
dig api.example.com
nslookup api.example.com

# Trace the full resolution path
dig +trace api.example.com

# Check specific nameserver
dig @ns1.example.com api.example.com
```

---

### Q3. What are load balancers and how do they work at different layers?

**Answer:**

Load balancers distribute incoming traffic across multiple backend servers to improve availability, scalability, and performance. They operate at different layers of the OSI model, each with distinct capabilities.

**Layer 4 (Transport) load balancers** operate at the TCP/UDP level. They route connections based on IP address and port without inspecting the application payload. They are fast and efficient because they do not need to parse HTTP headers. AWS Network Load Balancer (NLB) and GCP TCP/UDP Load Balancer are L4 load balancers.

**Layer 7 (Application) load balancers** operate at the HTTP/HTTPS level. They can route based on URL path, hostname, HTTP headers, and query parameters. They support features like SSL termination, HTTP/2, WebSocket, and request modification. AWS Application Load Balancer (ALB), GCP HTTP(S) Load Balancer, and NGINX are L7 load balancers.

| Feature | L4 (NLB) | L7 (ALB) |
|---|---|---|
| Routing basis | IP + Port | URL, headers, hostname |
| SSL termination | Pass-through or terminate | Terminate |
| Protocol support | TCP, UDP, TLS | HTTP, HTTPS, WebSocket, gRPC |
| Performance | Higher throughput, lower latency | Lower throughput, higher latency |
| Health checks | TCP, HTTP | HTTP with path/code matching |
| Use case | High-performance, non-HTTP | Web applications, APIs |

**Load balancing algorithms**: Round robin (distribute evenly), weighted round robin (distribute based on configured weights), least connections (route to the server with fewest active connections), and IP hash (route based on client IP, providing session affinity).

In Kubernetes, Services provide internal load balancing, and Ingress controllers provide external L7 load balancing. For production traffic, an external cloud load balancer typically sits in front of the Ingress controller.

---

### Q4. How do you implement CDN and caching strategies?

**Answer:**

Content Delivery Networks (CDNs) and caching strategies reduce latency and backend load by serving content from locations closer to users.

**CDN** distributes content to edge locations worldwide. When a user requests content, the CDN serves it from the nearest edge location. If the edge does not have the content cached, it fetches it from the origin server, caches it, and serves it. CDN providers include CloudFront (AWS), Cloud CDN (GCP), Azure CDN, and Cloudflare.

**CDN use cases**: Static assets (images, CSS, JavaScript), API responses that are cacheable (product listings, public data), video streaming, and software downloads.

**Cache-Control headers** define caching behaviour:
```
Cache-Control: public, max-age=86400        # Cache for 24 hours
Cache-Control: private, no-cache            # Must revalidate with origin
Cache-Control: no-store                     # Do not cache at all
```

**Application-level caching** using Redis or Memcached stores frequently accessed data in memory, reducing database queries. Common patterns include cache-aside (application checks cache first, falls back to database), write-through (write to cache and database simultaneously), and write-behind (write to cache immediately, asynchronously write to database).

**Cache invalidation** is the hard problem. Strategies include TTL-based expiration (simple but can serve stale data), event-based invalidation (purge cache when data changes), and versioned URLs (change the URL when content changes, e.g., `style.v2.css`).

---

### Q5. What is a service mesh and how does it handle networking?

**Answer:**

A service mesh provides a dedicated infrastructure layer for managing service-to-service communication. It handles load balancing, traffic routing, encryption, observability, and resilience at the network level, transparently to the application.

Service meshes are implemented through sidecar proxies (typically Envoy) deployed alongside each application container. All inbound and outbound traffic flows through the proxy, which applies configured policies.

**Traffic management** capabilities include canary routing (send X% of traffic to a new version), header-based routing (route based on user ID or experiment group), fault injection (introduce delays or errors for testing), and mirroring (copy traffic to a shadow service for testing).

**Security** capabilities include mutual TLS (encrypt all inter-service traffic), authorisation policies (control which services can communicate), and certificate management (automatic issuance and rotation).

**Observability** capabilities include request metrics (rate, error rate, latency for every service-to-service call), distributed tracing (automatic span creation at the proxy level), and access logs (detailed logging of every request).

For interviews, understand that service meshes add complexity and resource overhead. They are most valuable for large microservices deployments (20+ services) where consistent security, observability, and traffic management are difficult to implement at the application level. For smaller deployments, the overhead may not be justified.

---

### Q6. How do you troubleshoot network issues in a containerised environment?

**Answer:**

Network troubleshooting in containerised environments requires understanding the multiple networking layers: container networking, Kubernetes networking, cloud VPC networking, and external networking.

**Common issues and debugging steps:**

**Pod cannot reach another pod**:
```bash
# Check if DNS resolves
kubectl exec pod-a -- nslookup service-b
# Check if the port is reachable
kubectl exec pod-a -- curl -v http://service-b:8080/health
# Check NetworkPolicies
kubectl get networkpolicies -n <namespace>
# Check if the service has endpoints
kubectl get endpoints service-b
```

**Pod cannot reach external services**:
```bash
# Check if DNS resolves external names
kubectl exec pod-a -- nslookup api.external.com
# Check NAT Gateway / internet access
kubectl exec pod-a -- curl -v https://api.external.com
# Check egress NetworkPolicies
kubectl get networkpolicies -n <namespace> -o yaml | grep -A 20 "egress"
```

**Service returns 502/503/504**:
```bash
# Check if backend pods are ready
kubectl get pods -l app=service-b
# Check pod readiness probes
kubectl describe pod <pod-name> | grep -A 5 "Readiness"
# Check Ingress controller logs
kubectl logs -n ingress-nginx deploy/ingress-nginx-controller --tail=50
```

**Useful debugging tools**: `kubectl debug` (attach an ephemeral debug container), `nicolaka/netshoot` (network debugging container image with curl, nslookup, tcpdump, netstat), and `kubectl port-forward` (access services directly from your machine).

---

### Q7. How does IAM work and what are best practices?

**Answer:**

Identity and Access Management (IAM) controls who (identity) can do what (actions) on which resources (scope). IAM is the foundation of cloud security and is relevant to every DevOps practice.

**Core concepts**: Principals (users, groups, roles, service accounts), Policies (documents defining permissions), Actions (API operations like `s3:GetObject`), Resources (specific cloud resources identified by ARN), and Conditions (additional constraints like source IP or time).

**Principle of least privilege**: Grant only the permissions needed for the task. Start with no permissions and add specific permissions as needed, rather than starting with broad permissions and restricting.

**Best practices**:
- Use roles instead of long-lived access keys for applications and CI/CD pipelines
- Use OIDC federation for CI/CD (GitHub Actions OIDC to AWS, eliminating stored credentials)
- Require MFA for human users, especially for production access
- Use separate accounts/projects for different environments (AWS Organizations, GCP Projects)
- Review and audit IAM policies regularly
- Use permission boundaries to limit the maximum permissions a role can have
- Tag all IAM resources for governance and auditing

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ecr:GetDownloadUrlForLayer",
        "ecr:BatchGetImage",
        "ecr:BatchCheckLayerAvailability"
      ],
      "Resource": "arn:aws:ecr:eu-west-1:123456789012:repository/my-service"
    }
  ]
}
```

In Kubernetes, IAM integrates through IRSA (IAM Roles for Service Accounts) on EKS and Workload Identity on GKE, allowing pods to assume cloud IAM roles based on their Kubernetes service account.

---

### Q8. What is a zero-trust network architecture?

**Answer:**

Zero-trust networking operates on the principle that no network location, user, or device is inherently trusted. Every access request must be authenticated, authorised, and encrypted, regardless of whether it originates from inside or outside the network perimeter.

Traditional network security uses a perimeter model: everything inside the corporate network is trusted, and a firewall protects the perimeter. This model fails when attackers breach the perimeter (through phishing, compromised credentials, or supply chain attacks) because they gain unrestricted access to internal resources.

**Zero-trust principles for DevOps**:

**Identity-based access**: Authenticate every request using cryptographic identity (mTLS certificates, JWT tokens) rather than network location.

**Micro-segmentation**: Restrict network access to only the necessary communication paths. In Kubernetes, use Network Policies to allow only required pod-to-pod communication.

**Least-privilege access**: Every service, user, and CI/CD pipeline has only the minimum permissions needed. Cloud IAM, Kubernetes RBAC, and service mesh authorisation policies enforce this.

**Encryption everywhere**: All traffic is encrypted, including internal traffic between services. Service meshes provide transparent mTLS for inter-service communication.

**Continuous verification**: Trust is not permanent. Short-lived credentials (OIDC tokens, short-lived certificates) require frequent re-authentication. Access decisions are re-evaluated based on current context (device health, location, behaviour patterns).

---

### Q9. How do you manage SSL/TLS certificates in a DevOps context?

**Answer:**

SSL/TLS certificate management is an operational concern that directly impacts service availability. Expired certificates cause outages that are entirely preventable with proper automation.

**Automated certificate management**: cert-manager (Kubernetes) automates the issuance and renewal of TLS certificates from providers like Let's Encrypt, AWS ACM, and HashiCorp Vault. Certificates are automatically renewed before expiration.

```yaml
# cert-manager Certificate resource
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: api-tls
spec:
  secretName: api-tls-secret
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
  dnsNames:
    - api.example.com
    - "*.api.example.com"
```

**AWS Certificate Manager (ACM)** provides free, automatically renewed certificates for use with AWS services (ALB, CloudFront, API Gateway). ACM handles the entire lifecycle with no operational overhead.

**Internal certificates** for service-to-service mTLS are managed by the service mesh (Istio, Linkerd) or by a PKI system (Vault PKI, step-ca). These certificates are short-lived (hours to days) and automatically rotated.

**Certificate monitoring**: Alert when certificates are approaching expiration (30 days, 14 days, 7 days). Tools like Prometheus with the blackbox exporter can probe HTTPS endpoints and alert on certificate expiration.

---

### Q10. How do you design network security for a cloud-native application?

**Answer:**

Network security for cloud-native applications involves multiple layers, each providing defence in depth.

**Perimeter security**: WAF (Web Application Firewall) filters malicious HTTP traffic (SQL injection, XSS, bot traffic). DDoS protection (AWS Shield, Cloudflare) absorbs volumetric attacks. Rate limiting prevents abuse.

**Network segmentation**: VPC subnets separate public-facing, application, and data tiers. Security groups restrict traffic between tiers. Kubernetes Network Policies restrict pod-to-pod communication.

**Encryption**: TLS for all external traffic. mTLS for internal service-to-service traffic. Encryption at rest for all stored data (databases, object storage, volumes).

**Access control**: IAM policies restrict cloud resource access. Kubernetes RBAC restricts cluster access. Service mesh authorisation policies restrict service-to-service access. VPN or bastion hosts for administrative access.

**Monitoring and detection**: VPC Flow Logs capture network traffic metadata. GuardDuty (AWS) and Security Command Center (GCP) detect anomalous network behaviour. Container runtime security (Falco) detects unexpected network connections from containers.

The principle of defence in depth means that no single security measure is relied upon exclusively. If an attacker bypasses the WAF, security groups limit lateral movement. If they compromise a pod, Network Policies prevent access to other pods. If they exfiltrate data, encryption makes it unusable. Each layer reduces the blast radius of a potential breach.
