# Cloud Architecture Patterns

## Overview

Cloud architecture patterns are fundamental to DevOps work. This file covers multi-cloud strategies, high availability patterns, and cloud-native design principles for interview preparation.

---

### Q1. What are the key cloud architecture patterns for high availability?

**Answer:**

High availability (HA) architecture ensures that services remain operational despite component failures. Cloud platforms enable HA through geographic distribution and redundancy at every layer.

**Multi-AZ (Availability Zone) deployment** distributes resources across multiple data centres within a region. AZs are physically separated but connected by low-latency networking. If one AZ experiences an outage, resources in other AZs continue serving traffic. This is the minimum HA configuration for production workloads.

**Multi-region deployment** distributes resources across geographically distant regions. This protects against regional outages and reduces latency for globally distributed users. Multi-region adds complexity in data replication, consistency, and failover orchestration.

**Active-active** architecture serves traffic from multiple locations simultaneously. Each location can handle the full traffic load. If one location fails, the others absorb its traffic. This requires data replication and conflict resolution between locations.

**Active-passive** architecture serves traffic from a primary location while maintaining a standby location. If the primary fails, traffic is redirected to the standby through DNS or load balancer failover. This is simpler than active-active but has a recovery time while the standby warms up.

| Pattern | Availability | Complexity | Cost | Latency |
|---|---|---|---|---|
| Single AZ | ~99.9% | Low | Low | Regional |
| Multi-AZ | ~99.99% | Medium | Medium | Regional |
| Multi-Region Active-Passive | ~99.99% | High | High | Regional |
| Multi-Region Active-Active | ~99.999% | Very High | Very High | Global |

The choice depends on the service's SLO requirements and the business impact of downtime. Most services start with multi-AZ and evolve to multi-region only when the business case justifies the additional complexity and cost.

---

### Q2. How do you design for failure in the cloud?

**Answer:**

Designing for failure accepts that individual components will fail and builds systems that continue operating despite these failures. This is a fundamental principle of cloud-native architecture.

**Assume everything fails**: Hard drives fail, instances terminate, networks partition, AZs go offline, and even entire regions can be disrupted. Design each layer to tolerate failures in the layer below it.

**Redundancy** eliminates single points of failure. Run multiple instances behind a load balancer. Use database replicas. Deploy across multiple AZs. Replicate data to multiple storage locations.

**Loose coupling** limits the blast radius of failures. Services communicate through asynchronous messages (queues) rather than synchronous calls where possible. This means that if Service B is down, Service A can continue processing by queuing messages for later delivery.

**Circuit breakers** prevent cascading failures. When a downstream service is failing, the circuit breaker stops sending requests and returns a fallback response. This prevents the failure from propagating upstream and exhausting resources.

**Graceful degradation** provides reduced functionality rather than complete failure. If the recommendation engine is down, show default recommendations. If the image service is slow, show placeholder images. If the search index is stale, show cached results.

**Health checks and auto-healing**: Load balancers continuously check instance health and stop routing traffic to unhealthy instances. Auto-scaling groups replace failed instances. Kubernetes restarts crashed containers. These mechanisms provide automatic recovery without human intervention.

**Timeouts and retries**: Every network call should have a timeout. Without timeouts, a slow dependency can cause resource exhaustion in the calling service. Retries should use exponential backoff with jitter to avoid thundering herd problems.

---

### Q3. What is the Well-Architected Framework?

**Answer:**

The AWS Well-Architected Framework (with similar frameworks from GCP and Azure) provides a set of best practices for evaluating and improving cloud architectures. It consists of six pillars that together define a well-designed cloud workload.

**Operational Excellence** focuses on running and monitoring systems to deliver business value and continually improve processes. Key practices include infrastructure as code, automated deployments, observability, and incident management.

**Security** focuses on protecting data, systems, and assets. Key practices include identity and access management (IAM), encryption at rest and in transit, network security (VPCs, security groups), and detective controls (CloudTrail, GuardDuty).

**Reliability** focuses on the ability to recover from failures and meet demand. Key practices include multi-AZ deployment, auto-scaling, backup and recovery, and chaos testing.

**Performance Efficiency** focuses on using computing resources efficiently. Key practices include right-sizing instances, using managed services, caching, and content delivery networks.

**Cost Optimisation** focuses on avoiding unnecessary costs. Key practices include right-sizing, reserved instances/savings plans, spot instances for fault-tolerant workloads, and resource lifecycle management.

**Sustainability** focuses on minimising environmental impact. Key practices include right-sizing (reducing over-provisioning), using efficient instance types, and optimising data transfer.

In interviews, referencing the Well-Architected Framework demonstrates that you think systematically about cloud architecture across multiple dimensions, not just functionality.

---

### Q4. How do you implement disaster recovery in the cloud?

**Answer:**

Disaster recovery (DR) planning ensures that critical services can be restored after a major disruption. Cloud platforms provide the infrastructure for implementing DR strategies, but the strategy and automation must be designed by the engineering team.

**Recovery objectives** define the DR requirements:
- **RTO (Recovery Time Objective)**: Maximum acceptable time from disaster to service restoration
- **RPO (Recovery Point Objective)**: Maximum acceptable amount of data loss, measured in time

**DR strategies** range from low cost / high RTO to high cost / low RTO:

| Strategy | RTO | RPO | Cost | Description |
|---|---|---|---|---|
| Backup & Restore | Hours | Hours | Low | Restore from backups into new infrastructure |
| Pilot Light | Minutes-Hours | Minutes | Medium | Minimal infrastructure running, scale up on failover |
| Warm Standby | Minutes | Seconds | Medium-High | Scaled-down copy running, scale up on failover |
| Multi-Site Active | Seconds | Near-zero | High | Full copy running, instant failover |

**Implementation with IaC**: Terraform and CloudFormation enable rapid infrastructure recreation. If all infrastructure is defined in code, a new environment can be provisioned from scratch in a secondary region. Combined with data replication, this provides the "backup and restore" strategy with improved RTO.

**Data replication** is the most critical and complex aspect of DR. Database replication (RDS cross-region read replicas, DynamoDB Global Tables), object storage replication (S3 cross-region replication), and message queue replication all need to be configured and tested.

**DR testing** must be conducted regularly (at least annually) to verify that the DR plan works. Many organisations discover during their first DR test that the plan has gaps: missing permissions, outdated scripts, or untested data restoration procedures.

---

### Q5. What is the shared responsibility model in cloud security?

**Answer:**

The shared responsibility model defines the security responsibilities of the cloud provider and the customer. Understanding this boundary is essential for designing secure cloud architectures.

**Cloud provider responsibilities** ("security of the cloud"): Physical security of data centres, hardware maintenance and patching, network infrastructure, hypervisor security, and managed service infrastructure.

**Customer responsibilities** ("security in the cloud"): Operating system patching (for IaaS), application security, data encryption, identity and access management, network configuration (security groups, NACLs), and compliance.

The boundary shifts depending on the service model:

| Layer | IaaS (EC2) | PaaS (ECS/Lambda) | SaaS (S3/DynamoDB) |
|---|---|---|---|
| Application | Customer | Customer | Provider |
| Runtime | Customer | Provider | Provider |
| OS | Customer | Provider | Provider |
| Virtualisation | Provider | Provider | Provider |
| Infrastructure | Provider | Provider | Provider |

**Practical implications for DevOps**: When using EC2, you must patch the OS, configure firewalls, and manage user access. When using Lambda, the provider handles the runtime, and you focus on application code and IAM permissions. When using DynamoDB, you focus on data encryption and access policies.

---

### Q6. How do you implement infrastructure automation across multiple cloud providers?

**Answer:**

Multi-cloud infrastructure automation requires tools and practices that abstract provider-specific details while leveraging provider-specific capabilities where needed.

**Terraform** is the most common tool for multi-cloud provisioning because it supports all major providers through a consistent workflow. The same `plan` and `apply` commands work regardless of whether the target is AWS, GCP, or Azure. However, the resource types and configurations are provider-specific.

```hcl
# Multi-cloud example: Terraform with AWS and GCP
provider "aws" {
  region = "eu-west-1"
}

provider "google" {
  project = "my-project"
  region  = "europe-west1"
}

# AWS resources
resource "aws_instance" "web" {
  ami           = "ami-abc123"
  instance_type = "t3.medium"
}

# GCP resources
resource "google_compute_instance" "web" {
  name         = "web-server"
  machine_type = "e2-medium"
  zone         = "europe-west1-b"
}
```

**Kubernetes** provides a consistent application deployment layer across clouds. Applications packaged as containers and deployed to Kubernetes run the same way on EKS (AWS), GKE (GCP), and AKS (Azure). This reduces application-level lock-in while allowing infrastructure-level provider selection.

**Abstraction layers** like Crossplane and Pulumi provide higher-level abstractions that can target multiple clouds. However, abstraction always involves trade-offs: you gain portability but lose access to provider-specific features and optimisations.

**Practical multi-cloud considerations**: True multi-cloud (running the same workload on multiple providers simultaneously) is complex and rarely justified. More common patterns include using different providers for different workloads (AWS for compute, GCP for data analytics), multi-cloud for DR (primary on AWS, DR on GCP), and avoiding single-provider lock-in for negotiating leverage.

---

### Q7. What are managed services and when should you use them versus self-managed?

**Answer:**

Managed services are cloud provider offerings where the provider handles infrastructure provisioning, patching, scaling, and availability. Examples include RDS (managed databases), EKS (managed Kubernetes), Lambda (serverless compute), and SQS (managed message queues).

**Advantages of managed services**: Reduced operational burden (provider handles patching, backups, scaling), built-in high availability (multi-AZ by default for most services), automatic scaling (serverless services scale automatically), and security patches applied by the provider.

**Disadvantages of managed services**: Higher per-unit cost (you pay for the management overhead), less customisation (cannot tune low-level parameters), vendor lock-in (migrating to another provider requires re-architecture), and limited debugging (less visibility into the underlying infrastructure).

**Decision framework**:

Use managed services when: the service is not a competitive differentiator, the operational overhead of self-managing is not justified, the team lacks deep expertise in the specific technology, and rapid time-to-market is important.

Use self-managed when: specific customisation or tuning is required, cost at scale is a primary concern (managed services become expensive at high volume), regulatory requirements mandate specific control over the infrastructure, and the team has deep expertise and capacity to operate the service.

In practice, most organisations use a mix: managed databases (RDS, Cloud SQL) because database operations require deep expertise, managed Kubernetes (EKS, GKE) because Kubernetes control plane operations are complex, but self-managed monitoring (Prometheus) because the team needs full control over the observability stack.

---

### Q8. How do you manage cloud costs effectively?

**Answer:**

Cloud cost management is a critical DevOps responsibility because cloud spending can grow rapidly without active management. Effective cost management combines visibility, optimisation, and governance.

**Visibility** requires tagging all resources with cost allocation tags (team, environment, service, cost centre) and using cost analysis tools (AWS Cost Explorer, GCP Billing, Azure Cost Management) to understand spending by team, service, and environment.

**Right-sizing** adjusts resource allocation to match actual usage. Many organisations over-provision by 50% or more. Tools like AWS Compute Optimizer, GCP Recommender, and Kubernetes VPA analyse usage patterns and recommend right-sized configurations.

**Reserved capacity** (Reserved Instances, Savings Plans, Committed Use Discounts) provides 30-60% savings over on-demand pricing in exchange for 1-3 year commitments. Use reserved capacity for steady-state workloads that will run continuously.

**Spot/Preemptible instances** provide 60-90% savings for fault-tolerant workloads that can handle interruptions. Use spot instances for CI/CD runners, batch processing, and development environments.

**Lifecycle management** ensures that unused resources are identified and removed. Automate the shutdown of development environments outside business hours. Delete unattached EBS volumes and unused Elastic IPs. Set expiration policies on temporary resources.

**FinOps practices** embed cost awareness into the development process. Show teams their cloud spending. Set budgets and alerts. Include cost estimates in infrastructure change reviews. Make cloud cost a metric that teams track alongside performance and reliability.

---

### Q9. How do you implement auto-scaling in the cloud?

**Answer:**

Auto-scaling automatically adjusts the number of compute resources based on demand. Effective auto-scaling ensures that the application has sufficient capacity during peaks without over-provisioning during quiet periods.

**Horizontal scaling** adds or removes instances/containers. This is the primary scaling mechanism for stateless services. AWS Auto Scaling Groups, GCP Managed Instance Groups, and Kubernetes HPA provide horizontal scaling.

**Vertical scaling** increases or decreases the resources (CPU, memory) of existing instances. This is useful for stateful workloads that cannot easily be distributed across instances. Kubernetes VPA provides vertical scaling for pods.

**Scaling policies** define when and how to scale:

**Target tracking** maintains a target value for a specific metric (e.g., keep average CPU at 60%). The scaling system automatically adjusts the instance count to maintain the target.

**Step scaling** defines discrete scaling actions based on metric thresholds (e.g., add 2 instances when CPU > 70%, add 4 instances when CPU > 90%).

**Scheduled scaling** adjusts capacity based on known traffic patterns (e.g., scale up to 10 instances at 8 AM, scale down to 3 instances at 8 PM).

**Predictive scaling** uses machine learning to forecast demand and pre-scale before traffic increases. AWS provides predictive scaling for Auto Scaling Groups.

**Best practices**: Scale on application metrics (request count, queue depth) rather than infrastructure metrics (CPU) when possible. Set conservative scale-down policies to avoid oscillation. Always set minimum and maximum limits. Test scaling behaviour under load before relying on it in production. Monitor scaling events and alert when the maximum limit is reached.

---

### Q10. What is serverless architecture and when is it appropriate?

**Answer:**

Serverless architecture runs application code without managing server infrastructure. The cloud provider automatically provisions, scales, and manages the compute resources. The customer pays only for the resources consumed during execution, with no charge for idle time.

**Key serverless services**: AWS Lambda (compute), API Gateway (HTTP routing), DynamoDB (database), SQS (messaging), S3 (storage), and Step Functions (orchestration). GCP and Azure provide equivalent services.

**Advantages**: No server management, automatic scaling from zero to thousands of concurrent executions, pay-per-use pricing (cost-effective for sporadic workloads), and reduced operational overhead.

**Disadvantages**: Cold start latency (functions take time to initialise after idle periods), execution time limits (Lambda: 15 minutes), vendor lock-in (serverless services are highly provider-specific), debugging complexity (distributed, ephemeral execution environment), and cost at high volume (continuously running workloads are cheaper on containers or VMs).

**Appropriate use cases**: Event-driven processing (file upload triggers processing), API backends with variable traffic (high peaks, long quiet periods), scheduled tasks (cron-like jobs), data pipelines (ETL processing), and webhooks.

**Inappropriate use cases**: Long-running processes (batch jobs > 15 minutes), applications requiring persistent connections (WebSocket servers), high-throughput steady-state workloads (cheaper on containers), and applications requiring sub-millisecond latency (cold starts add latency).

In DevOps, serverless reduces operational burden but requires different monitoring, debugging, and deployment practices than container-based or VM-based architectures. Understanding when serverless is appropriate and when it is not demonstrates architectural judgement in interviews.
