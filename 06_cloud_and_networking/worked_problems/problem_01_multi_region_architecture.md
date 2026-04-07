# Problem 01: Multi-Region Architecture

## Problem Statement

Your company's SaaS platform currently runs in a single AWS region (eu-west-1). The SLO is 99.99% availability, but single-region deployment can only realistically achieve 99.95%. Additionally, users in North America experience 200ms+ latency. Design a multi-region architecture that meets the availability SLO and provides sub-100ms latency for both European and North American users.

---

## Worked Solution

### Step 1: Select Regions

- Primary: eu-west-1 (Ireland) -- existing deployment
- Secondary: us-east-1 (Virginia) -- large user base, good connectivity
- Architecture: Active-active (both regions serve traffic simultaneously)

### Step 2: Architecture Overview

```
Users (EU) --> CloudFront --> Route 53 (latency-based) --> ALB eu-west-1 --> EKS eu-west-1
Users (US) --> CloudFront --> Route 53 (latency-based) --> ALB us-east-1 --> EKS us-east-1
                                                                              |
                                                        Aurora Global Database (primary: eu-west-1)
                                                        ElastiCache (per-region)
                                                        S3 (cross-region replication)
```

### Step 3: Data Layer Design

**Database**: Aurora Global Database with the primary in eu-west-1 and a read replica in us-east-1. Reads are served locally in each region. Writes are forwarded to the primary region (adds ~80ms latency for US writes).

For write-heavy workloads, consider Aurora Multi-Master (both regions accept writes) at the cost of potential write conflicts.

**Cache**: Redis (ElastiCache) deployed independently in each region. Cache is populated from the local database replica. Cache invalidation is handled through application-level events (SNS cross-region).

**Object storage**: S3 with cross-region replication ensures static assets are available in both regions.

### Step 4: Traffic Routing

```hcl
# Route 53 latency-based routing
resource "aws_route53_record" "api" {
  zone_id        = aws_route53_zone.main.zone_id
  name           = "api.example.com"
  type           = "A"
  set_identifier = "eu-west-1"

  alias {
    name                   = aws_lb.eu.dns_name
    zone_id                = aws_lb.eu.zone_id
    evaluate_target_health = true
  }

  latency_routing_policy {
    region = "eu-west-1"
  }
}

resource "aws_route53_record" "api_us" {
  zone_id        = aws_route53_zone.main.zone_id
  name           = "api.example.com"
  type           = "A"
  set_identifier = "us-east-1"

  alias {
    name                   = aws_lb.us.dns_name
    zone_id                = aws_lb.us.zone_id
    evaluate_target_health = true
  }

  latency_routing_policy {
    region = "us-east-1"
  }
}
```

Route 53 health checks monitor each region's ALB. If a region fails health checks, Route 53 automatically routes all traffic to the healthy region.

### Step 5: Deployment Strategy

Deploy to both regions through a single GitOps pipeline:

1. CI builds and tests the application (single pipeline)
2. Image is pushed to ECR in both regions (cross-region replication)
3. ArgoCD in each region deploys the same image
4. Canary deployment in eu-west-1 first, then us-east-1 30 minutes later
5. If canary fails in eu-west-1, us-east-1 deployment is cancelled

### Step 6: Failover Testing

- Monthly automated failover tests (disable one region's health check, verify traffic shifts)
- Quarterly GameDay exercises (simulate region-level failure)
- Continuous synthetic monitoring from both regions

### Step 7: Cost Implications

Multi-region approximately doubles infrastructure cost. Mitigate through right-sizing (the secondary region can be smaller if it handles less traffic normally), reserved instances in both regions, and data transfer optimisation (minimise cross-region data transfer).
