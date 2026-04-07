# Problem 02: Drift Detection Strategy

## Problem Statement

Your organisation manages cloud infrastructure with Terraform, but engineers occasionally make manual changes through the AWS console. These changes cause drift between the Terraform state and reality, leading to failed Terraform applies, unexpected resource modifications, and compliance violations. Design a drift detection and remediation strategy.

---

## Worked Solution

### Step 1: Understand the Drift Problem

Drift occurs when the actual state of infrastructure differs from the desired state in Terraform. Common causes include manual console changes during incident response, automated processes (auto-scaling, AWS-managed updates), direct API calls from scripts not managed by Terraform, and resources created outside Terraform that should be managed.

### Step 2: Implement Automated Drift Detection

Create a scheduled pipeline that runs `terraform plan` against all managed state files:

```yaml
# .github/workflows/drift-detection.yml
name: Drift Detection
on:
  schedule:
    - cron: '0 6 * * *'  # Daily at 6 AM UTC

jobs:
  detect-drift:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        component: [networking, compute, database, monitoring]
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3

      - name: Terraform Init
        run: terraform -chdir=infrastructure/${{ matrix.component }} init

      - name: Detect Drift
        id: plan
        run: |
          terraform -chdir=infrastructure/${{ matrix.component }} plan -detailed-exitcode -out=plan.tfplan 2>&1 | tee plan-output.txt
          echo "exit_code=$?" >> $GITHUB_OUTPUT
        continue-on-error: true

      - name: Report Drift
        if: steps.plan.outputs.exit_code == '2'
        run: |
          # Post to Slack
          DRIFT_SUMMARY=$(terraform -chdir=infrastructure/${{ matrix.component }} show -no-color plan.tfplan | head -50)
          curl -X POST "$SLACK_WEBHOOK" -d "{\"text\": \"Drift detected in ${{ matrix.component }}:\n\`\`\`${DRIFT_SUMMARY}\`\`\`\"}"

      - name: Create Issue
        if: steps.plan.outputs.exit_code == '2'
        uses: actions/github-script@v7
        with:
          script: |
            const plan = require('fs').readFileSync('plan-output.txt', 'utf8');
            github.rest.issues.create({
              owner: context.repo.owner,
              repo: context.repo.repo,
              title: `Drift detected: ${{ matrix.component }}`,
              body: `## Drift Report\n\`\`\`\n${plan.substring(0, 5000)}\n\`\`\``,
              labels: ['drift', 'infrastructure']
            });
```

### Step 3: Implement AWS Config for Real-Time Detection

AWS Config evaluates resource compliance continuously, not just when Terraform runs:

```hcl
# AWS Config rule: detect untagged resources
resource "aws_config_config_rule" "required_tags" {
  name = "required-tags"
  source {
    owner             = "AWS"
    source_identifier = "REQUIRED_TAGS"
  }
  input_parameters = jsonencode({
    tag1Key   = "ManagedBy"
    tag1Value = "terraform"
    tag2Key   = "Environment"
  })
}

# AWS Config rule: detect public S3 buckets
resource "aws_config_config_rule" "s3_public" {
  name = "s3-bucket-public-read-prohibited"
  source {
    owner             = "AWS"
    source_identifier = "S3_BUCKET_PUBLIC_READ_PROHIBITED"
  }
}

# SNS notification for non-compliant resources
resource "aws_config_delivery_channel" "this" {
  sns_topic_arn = aws_sns_topic.config_alerts.arn
}
```

### Step 4: Define a Drift Remediation Process

| Drift Type | Response | Timeline |
|---|---|---|
| Security-critical (public exposure, missing encryption) | Immediate auto-remediation or manual fix | Hours |
| Tag drift (missing or incorrect tags) | Auto-remediation via pipeline | 24 hours |
| Configuration drift (changed settings) | Investigate cause, update Terraform or revert | 48 hours |
| Intentional change (incident response) | Update Terraform to match, document reason | 1 week |

### Step 5: Implement Auto-Remediation for Safe Cases

For low-risk drift (tag corrections, security group rule additions), auto-remediation applies the Terraform state:

```yaml
  auto-remediate:
    needs: detect-drift
    if: needs.detect-drift.outputs.drift_type == 'tags-only'
    runs-on: ubuntu-latest
    environment: auto-remediation
    steps:
      - run: terraform apply -auto-approve -target=module.tags plan.tfplan
```

For high-risk drift (resource replacements, data-bearing resources), create an issue and require human review.

### Step 6: Prevent Drift Proactively

- **Restrict console access**: Use read-only IAM policies for most engineers. Write access is granted only for incident response through a break-glass procedure.
- **SCP policies**: AWS Service Control Policies can prevent specific actions (like creating untagged resources) at the organisation level.
- **Education**: Train teams that manual changes will be reverted by drift detection and that all changes should go through Terraform.
- **Fast Terraform pipeline**: If the Terraform pipeline is slow or difficult to use, engineers will bypass it. Ensure the pipeline is fast and self-service.

### Step 7: Dashboard and Metrics

Track drift metrics over time:
- Number of drift incidents per week (trending down indicates improving discipline)
- Time to detect drift (target: under 24 hours)
- Time to remediate drift (target: under 48 hours)
- Percentage of drift caused by manual changes vs automated processes
- Components with most frequent drift (focus improvement efforts)
