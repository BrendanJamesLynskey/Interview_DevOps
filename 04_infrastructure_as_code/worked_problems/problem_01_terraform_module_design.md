# Problem 01: Terraform Module Design

## Problem Statement

Your organisation runs 20 microservices on AWS EKS. Each service needs a standard set of AWS resources: an ECR repository, an IAM role for the service account (IRSA), a CloudWatch log group, and optional RDS and ElastiCache instances. Currently, each team copies and pastes Terraform code, leading to inconsistency and configuration drift. Design a reusable Terraform module that standardises service provisioning.

---

## Worked Solution

### Step 1: Define the Module Interface

```hcl
# modules/microservice/variables.tf

variable "service_name" {
  type        = string
  description = "Name of the microservice"
  validation {
    condition     = can(regex("^[a-z][a-z0-9-]{2,28}[a-z0-9]$", var.service_name))
    error_message = "Service name must be 4-30 lowercase alphanumeric characters or hyphens."
  }
}

variable "environment" {
  type        = string
  description = "Environment (dev, staging, production)"
  validation {
    condition     = contains(["dev", "staging", "production"], var.environment)
    error_message = "Environment must be dev, staging, or production."
  }
}

variable "eks_cluster_name" {
  type        = string
  description = "Name of the EKS cluster"
}

variable "eks_oidc_provider_arn" {
  type        = string
  description = "ARN of the EKS OIDC provider for IRSA"
}

variable "namespace" {
  type        = string
  description = "Kubernetes namespace for the service"
  default     = null  # Defaults to service_name
}

variable "database" {
  type = object({
    enabled        = bool
    engine         = optional(string, "postgres")
    engine_version = optional(string, "16")
    instance_class = optional(string, "db.t3.medium")
    storage_gb     = optional(number, 20)
  })
  default = { enabled = false }
}

variable "cache" {
  type = object({
    enabled    = bool
    node_type  = optional(string, "cache.t3.micro")
    num_nodes  = optional(number, 1)
  })
  default = { enabled = false }
}

variable "iam_policy_statements" {
  type = list(object({
    effect    = string
    actions   = list(string)
    resources = list(string)
  }))
  default     = []
  description = "Additional IAM policy statements for the service role"
}

variable "log_retention_days" {
  type    = number
  default = 30
}

variable "tags" {
  type    = map(string)
  default = {}
}
```

### Step 2: Implement the Module Resources

```hcl
# modules/microservice/main.tf

locals {
  namespace = coalesce(var.namespace, var.service_name)
  common_tags = merge(var.tags, {
    Service     = var.service_name
    Environment = var.environment
    ManagedBy   = "terraform"
  })
}

# ECR Repository
resource "aws_ecr_repository" "this" {
  name                 = var.service_name
  image_tag_mutability = "IMMUTABLE"
  image_scanning_configuration {
    scan_on_push = true
  }
  tags = local.common_tags
}

resource "aws_ecr_lifecycle_policy" "this" {
  repository = aws_ecr_repository.this.name
  policy = jsonencode({
    rules = [{
      rulePriority = 1
      description  = "Keep last 20 images"
      selection = {
        tagStatus   = "any"
        countType   = "imageCountMoreThan"
        countNumber = 20
      }
      action = { type = "expire" }
    }]
  })
}

# IAM Role for Service Account (IRSA)
data "aws_iam_policy_document" "assume_role" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]
    principals {
      type        = "Federated"
      identifiers = [var.eks_oidc_provider_arn]
    }
    condition {
      test     = "StringEquals"
      variable = "${replace(var.eks_oidc_provider_arn, "/^arn:aws:iam::\\d+:oidc-provider\\//", "")}:sub"
      values   = ["system:serviceaccount:${local.namespace}:${var.service_name}"]
    }
  }
}

resource "aws_iam_role" "this" {
  name               = "${var.environment}-${var.service_name}"
  assume_role_policy = data.aws_iam_policy_document.assume_role.json
  tags               = local.common_tags
}

# CloudWatch Log Group
resource "aws_cloudwatch_log_group" "this" {
  name              = "/eks/${var.environment}/${var.service_name}"
  retention_in_days = var.log_retention_days
  tags              = local.common_tags
}
```

### Step 3: Implement Optional Resources

```hcl
# modules/microservice/database.tf

resource "aws_db_instance" "this" {
  count = var.database.enabled ? 1 : 0

  identifier     = "${var.environment}-${var.service_name}"
  engine         = var.database.engine
  engine_version = var.database.engine_version
  instance_class = var.database.instance_class

  allocated_storage = var.database.storage_gb
  storage_encrypted = true

  db_name  = replace(var.service_name, "-", "_")
  username = "admin"
  password = random_password.db[0].result

  vpc_security_group_ids = [aws_security_group.db[0].id]
  db_subnet_group_name   = aws_db_subnet_group.this[0].name

  backup_retention_period = var.environment == "production" ? 7 : 1
  deletion_protection     = var.environment == "production"
  skip_final_snapshot     = var.environment != "production"

  tags = local.common_tags

  lifecycle {
    prevent_destroy = false  # Overridden in production via tfvars
  }
}

resource "random_password" "db" {
  count   = var.database.enabled ? 1 : 0
  length  = 32
  special = false
}

resource "aws_secretsmanager_secret" "db" {
  count = var.database.enabled ? 1 : 0
  name  = "${var.environment}/${var.service_name}/database"
  tags  = local.common_tags
}

resource "aws_secretsmanager_secret_version" "db" {
  count     = var.database.enabled ? 1 : 0
  secret_id = aws_secretsmanager_secret.db[0].id
  secret_string = jsonencode({
    host     = aws_db_instance.this[0].endpoint
    port     = aws_db_instance.this[0].port
    username = aws_db_instance.this[0].username
    password = random_password.db[0].result
    dbname   = aws_db_instance.this[0].db_name
  })
}
```

### Step 4: Define Outputs

```hcl
# modules/microservice/outputs.tf

output "ecr_repository_url" {
  value = aws_ecr_repository.this.repository_url
}

output "iam_role_arn" {
  value = aws_iam_role.this.arn
}

output "log_group_name" {
  value = aws_cloudwatch_log_group.this.name
}

output "database_endpoint" {
  value = var.database.enabled ? aws_db_instance.this[0].endpoint : null
}

output "database_secret_arn" {
  value = var.database.enabled ? aws_secretsmanager_secret.db[0].arn : null
}

output "service_account_annotation" {
  value = "eks.amazonaws.com/role-arn: ${aws_iam_role.this.arn}"
  description = "Annotation to add to the Kubernetes ServiceAccount"
}
```

### Step 5: Usage Example

```hcl
# environments/production/services.tf

module "order_service" {
  source = "../../modules/microservice"

  service_name          = "order-service"
  environment           = "production"
  eks_cluster_name      = module.eks.cluster_name
  eks_oidc_provider_arn = module.eks.oidc_provider_arn

  database = {
    enabled        = true
    instance_class = "db.r5.large"
    storage_gb     = 100
  }

  cache = {
    enabled   = true
    node_type = "cache.r5.large"
    num_nodes = 2
  }

  iam_policy_statements = [
    {
      effect    = "Allow"
      actions   = ["sqs:SendMessage", "sqs:ReceiveMessage"]
      resources = [aws_sqs_queue.order_events.arn]
    }
  ]

  tags = local.common_tags
}
```

### Step 6: Testing

Test the module with Terratest:

```go
func TestMicroserviceModule(t *testing.T) {
    terraformOptions := terraform.WithDefaultRetryableErrors(t, &terraform.Options{
        TerraformDir: "../examples/basic",
        Vars: map[string]interface{}{
            "service_name": "test-service",
            "environment":  "dev",
        },
    })
    defer terraform.Destroy(t, terraformOptions)
    terraform.InitAndApply(t, terraformOptions)

    ecrURL := terraform.Output(t, terraformOptions, "ecr_repository_url")
    assert.Contains(t, ecrURL, "test-service")
}
```
