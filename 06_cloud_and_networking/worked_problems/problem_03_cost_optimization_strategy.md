# Problem 03: Cost Optimization Strategy

## Problem Statement

Your organisation's monthly AWS bill has grown from $50,000 to $200,000 over the past year. The CFO has asked you to reduce spending by 30% without impacting service reliability. Current infrastructure includes 3 EKS clusters (dev, staging, production), 15 RDS instances, extensive use of on-demand EC2 instances, and 50 TB of S3 storage. Design a cost optimisation strategy.

---

## Worked Solution

### Step 1: Cost Analysis

Enable AWS Cost Explorer and set up cost allocation tags to understand spending by category:

| Category | Monthly Cost | % of Total |
|---|---|---|
| EC2 (EKS nodes) | $80,000 | 40% |
| RDS instances | $50,000 | 25% |
| Data transfer | $25,000 | 12.5% |
| S3 storage | $15,000 | 7.5% |
| Other (NAT GW, ELB, etc.) | $30,000 | 15% |

### Step 2: Quick Wins (Weeks 1-4, target: $30,000 savings)

**Dev environment scheduling**: Shut down the dev EKS cluster outside business hours (8 PM - 8 AM weekdays, all weekend). This reduces dev compute by 60%.

```hcl
# Karpenter provisioner with scheduling
apiVersion: karpenter.sh/v1alpha5
kind: Provisioner
metadata:
  name: dev-nodes
spec:
  ttlSecondsAfterEmpty: 300  # Scale to zero after 5 min idle
```

Savings: ~$15,000/month

**Delete unused resources**: Identify and remove unattached EBS volumes, unused Elastic IPs, old snapshots, and orphaned load balancers.

```bash
# Find unattached EBS volumes
aws ec2 describe-volumes --filters "Name=status,Values=available" \
  --query "Volumes[*].{ID:VolumeId,Size:Size,Created:CreateTime}"
```

Savings: ~$5,000/month

**Right-size RDS instances**: Analyse CloudWatch metrics for RDS CPU and memory utilisation. Many instances are likely over-provisioned.

| Instance | Current Type | Avg CPU | Recommended | Savings |
|---|---|---|---|---|
| orders-db | db.r5.2xlarge | 15% | db.r5.large | 75% |
| auth-db | db.r5.xlarge | 8% | db.r5.large | 50% |
| analytics-db | db.r5.4xlarge | 45% | db.r5.2xlarge | 50% |

Savings: ~$10,000/month

### Step 3: Medium-Term Optimisations (Months 2-3, target: $20,000 savings)

**Reserved Instances / Savings Plans**: Purchase 1-year Savings Plans for stable production workloads. Compute Savings Plans provide ~30% discount over on-demand.

Production EKS nodes run 24/7 with predictable capacity. Reserve the base capacity:

Savings: ~$15,000/month

**S3 lifecycle policies**: Move infrequently accessed data to cheaper storage tiers.

```hcl
resource "aws_s3_bucket_lifecycle_configuration" "main" {
  bucket = aws_s3_bucket.data.id
  rule {
    id     = "archive-old-data"
    status = "Enabled"
    transition {
      days          = 30
      storage_class = "STANDARD_IA"
    }
    transition {
      days          = 90
      storage_class = "GLACIER"
    }
    expiration {
      days = 365
    }
  }
}
```

Savings: ~$5,000/month

### Step 4: Architectural Optimisations (Months 3-6, target: $10,000 savings)

**Spot instances for non-production**: Use Spot instances for dev/staging EKS nodes (60-80% cheaper than on-demand).

**NAT Gateway optimisation**: NAT Gateways are expensive ($0.045/GB processed). Use VPC endpoints for AWS services (S3, DynamoDB, ECR) to reduce NAT Gateway traffic.

**Data transfer optimisation**: Ensure services communicate within the same AZ where possible. Use VPC endpoints instead of public endpoints. Compress data in transit.

### Step 5: Governance and Sustainability

**Tagging enforcement**: Require cost allocation tags on all resources. Use AWS Config rules to detect untagged resources.

**Budget alerts**: Set per-team monthly budgets with alerts at 80% and 100%.

**Cost review process**: Monthly cost review meetings per team. Include cloud costs in sprint planning (consider cost implications of architectural decisions).

**FinOps dashboard**: Build a Grafana dashboard showing daily costs by team, service, and environment.

### Step 6: Summary

| Category | Current | Savings | New Cost |
|---|---|---|---|
| EC2/EKS | $80,000 | $35,000 | $45,000 |
| RDS | $50,000 | $10,000 | $40,000 |
| Data transfer | $25,000 | $5,000 | $20,000 |
| S3 | $15,000 | $5,000 | $10,000 |
| Other | $30,000 | $5,000 | $25,000 |
| **Total** | **$200,000** | **$60,000 (30%)** | **$140,000** |
