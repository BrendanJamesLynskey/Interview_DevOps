# Terraform and Provisioning

## Overview

Terraform is the most widely adopted infrastructure as code tool for provisioning cloud resources. Understanding Terraform concepts, patterns, and best practices is essential for DevOps interviews. This file covers Terraform fundamentals and advanced topics.

---

### Q1. What is Terraform and how does it work?

**Answer:**

Terraform is a declarative infrastructure as code tool created by HashiCorp. You define the desired state of your infrastructure in configuration files, and Terraform determines the actions needed to reach that state and executes them. Terraform supports hundreds of cloud providers and services through its provider plugin architecture.

The Terraform workflow follows three steps. `terraform init` initialises the working directory, downloads provider plugins, and configures the backend for state storage. `terraform plan` compares the desired state (configuration files) with the current state (state file) and produces an execution plan showing what actions will be taken. `terraform apply` executes the plan, making API calls to create, update, or delete resources.

Terraform uses a declarative approach: you describe what you want, not how to get there. If you define three EC2 instances and later change the configuration to five, Terraform determines that it needs to create two additional instances rather than recreating all five.

```hcl
# main.tf
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
  backend "s3" {
    bucket = "mycompany-terraform-state"
    key    = "production/network/terraform.tfstate"
    region = "eu-west-1"
  }
}

provider "aws" {
  region = "eu-west-1"
}

resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
  tags = {
    Name        = "production-vpc"
    Environment = "production"
  }
}
```

Terraform's strength lies in its provider ecosystem (supporting AWS, GCP, Azure, Kubernetes, GitHub, and hundreds of other services), its planning capability (showing changes before applying them), and its state management (tracking the mapping between configuration and real-world resources).

---

### Q2. How does Terraform state work and why is it important?

**Answer:**

Terraform state is a JSON file that maps the resources defined in your configuration to the real-world resources they represent. State is essential because Terraform needs to know which existing resources correspond to which configuration blocks to determine what changes to make.

When you run `terraform plan`, Terraform reads the state file to learn the current attributes of managed resources, compares them with the configuration, and produces a plan. Without state, Terraform would not know that the `aws_vpc.main` resource in your configuration corresponds to VPC `vpc-abc123` in AWS.

**Remote state backends** store state in a shared location rather than a local file. This is essential for team collaboration because all team members need access to the same state. Common backends include S3 (with DynamoDB for locking), Terraform Cloud, Azure Storage, and Google Cloud Storage.

```hcl
backend "s3" {
  bucket         = "mycompany-terraform-state"
  key            = "production/network/terraform.tfstate"
  region         = "eu-west-1"
  dynamodb_table = "terraform-locks"
  encrypt        = true
}
```

**State locking** prevents concurrent modifications. When one person runs `terraform apply`, the state is locked so that another person cannot run `apply` simultaneously, which could corrupt the state. DynamoDB provides locking for the S3 backend.

**State security** is critical because the state file contains sensitive information, including resource attributes, outputs, and sometimes secrets. State should be encrypted at rest (S3 server-side encryption), access-controlled (IAM policies), and never committed to version control.

**State operations** include `terraform state list` (list resources), `terraform state show` (inspect a resource), `terraform state mv` (rename or move a resource), and `terraform state rm` (remove a resource from state without destroying it). These commands are essential for state surgery when refactoring configurations.

---

### Q3. What are Terraform modules and how do you design them?

**Answer:**

Terraform modules are reusable, self-contained packages of Terraform configuration. A module encapsulates a set of related resources behind a defined interface of input variables and output values. Modules promote code reuse, consistency, and abstraction.

A module is simply a directory containing `.tf` files. The root module is the directory where you run `terraform apply`. Child modules are called from the root module using `module` blocks.

```hcl
# modules/vpc/main.tf
variable "cidr_block" {
  type        = string
  description = "CIDR block for the VPC"
}

variable "environment" {
  type        = string
  description = "Environment name (e.g., production, staging)"
}

resource "aws_vpc" "this" {
  cidr_block           = var.cidr_block
  enable_dns_hostnames = true
  tags = {
    Name        = "${var.environment}-vpc"
    Environment = var.environment
  }
}

resource "aws_subnet" "public" {
  count             = 3
  vpc_id            = aws_vpc.this.id
  cidr_block        = cidrsubnet(var.cidr_block, 8, count.index)
  availability_zone = data.aws_availability_zones.available.names[count.index]
  tags = {
    Name = "${var.environment}-public-${count.index}"
  }
}

output "vpc_id" {
  value = aws_vpc.this.id
}

output "public_subnet_ids" {
  value = aws_subnet.public[*].id
}
```

```hcl
# Root module calling the VPC module
module "vpc" {
  source      = "./modules/vpc"
  cidr_block  = "10.0.0.0/16"
  environment = "production"
}
```

**Module design principles** include: design modules around logical infrastructure components (VPC, EKS cluster, database), keep modules focused (one responsibility), define clear interfaces (input variables with types, descriptions, and validation), provide sensible defaults, document usage with examples, and version modules when shared across teams.

**Module sources** include local paths (`./modules/vpc`), Git repositories (`git::https://github.com/org/modules.git//vpc`), Terraform Registry (public and private), and S3/GCS buckets. For organisations, a private module registry enables versioned module distribution with access control.

---

### Q4. How do you manage multiple environments with Terraform?

**Answer:**

Managing multiple environments (development, staging, production) with Terraform requires a strategy that balances code reuse with environment-specific configuration. Several approaches exist.

**Workspaces** provide lightweight environment separation within a single configuration. Each workspace has its own state file but shares the same configuration. Environment-specific values are handled through conditional logic or variable files.

```bash
terraform workspace new staging
terraform workspace new production
terraform workspace select production
terraform apply -var-file="production.tfvars"
```

Workspaces are simple but have limitations: all environments share the same backend configuration, workspace names are the only differentiator, and accidentally applying the wrong workspace can have serious consequences.

**Directory-based separation** uses separate directories for each environment, each with its own backend configuration and variable values but sharing modules.

```
infrastructure/
├── modules/
│   ├── vpc/
│   ├── eks/
│   └── rds/
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── terraform.tfvars
│   ├── staging/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── terraform.tfvars
│   └── production/
│       ├── main.tf
│       ├── variables.tf
│       └── terraform.tfvars
```

This approach provides strong isolation between environments (separate state files, separate backend configurations) and makes it clear which environment is being modified. The trade-off is some duplication in the root module configuration across environments.

**Terragrunt** is a wrapper tool that addresses the duplication problem. It allows you to define shared configuration once and override environment-specific values:

```hcl
# terragrunt.hcl in production/
include "root" {
  path = find_in_parent_folders()
}

inputs = {
  environment    = "production"
  instance_type  = "m5.xlarge"
  min_replicas   = 3
}
```

The recommended approach for most organisations is directory-based separation with shared modules. This provides clear isolation, explicit configuration, and straightforward CI/CD pipeline design.

---

### Q5. How do you handle Terraform state drift?

**Answer:**

State drift occurs when the actual state of infrastructure differs from what Terraform's state file records. This can happen when someone makes manual changes through the cloud console, when another tool modifies resources, or when external processes (auto-scaling, automated patching) change resource attributes.

**Detecting drift** is done by running `terraform plan`. If the plan shows changes that you did not make in configuration, drift has occurred. Terraform compares the state file with the real infrastructure by querying the cloud provider API.

```bash
# Detect drift
terraform plan -detailed-exitcode
# Exit code 0: no changes
# Exit code 1: error
# Exit code 2: changes detected
```

**Automated drift detection** runs `terraform plan` on a schedule (daily or weekly) and alerts when drift is detected. This can be implemented as a CI pipeline triggered by a cron schedule.

**Resolving drift** depends on the cause:

If the manual change was intentional and should be preserved, update the Terraform configuration to match the current state, or use `terraform import` to bring the resource under Terraform management. Then run `terraform plan` to verify no changes are needed.

If the manual change was unintentional or should be reverted, run `terraform apply` to bring the infrastructure back to the desired state defined in the configuration.

If the resource was created outside Terraform and should now be managed, use `terraform import` to add it to the state:

```bash
terraform import aws_instance.web i-1234567890abcdef0
```

**Preventing drift** is better than detecting it. Restrict console access (use read-only roles for most users), require all changes through Terraform pipelines, use AWS Config Rules or Azure Policy to detect and alert on non-Terraform changes, and educate teams on the risks of manual changes.

**State refresh** (`terraform refresh` or the `-refresh=true` flag on plan/apply) updates the state file to match the current infrastructure. This is useful when external processes legitimately change resource attributes (such as auto-assigned IP addresses).

---

### Q6. What is the difference between Terraform and Pulumi?

**Answer:**

Terraform and Pulumi are both infrastructure as code tools that provision cloud resources, but they differ significantly in their approach to configuration authoring.

**Terraform** uses its own domain-specific language (HCL - HashiCorp Configuration Language). HCL is declarative, purpose-built for infrastructure configuration, and provides a consistent syntax regardless of the target cloud provider. Terraform's ecosystem is mature, with a large provider library and extensive community documentation.

**Pulumi** uses general-purpose programming languages (TypeScript, Python, Go, Java, C#) to define infrastructure. This allows developers to use familiar languages, IDEs, testing frameworks, and software engineering practices for infrastructure code. Pulumi's approach appeals to developers who prefer working in languages they already know.

| Aspect | Terraform (HCL) | Pulumi |
|---|---|---|
| Language | HCL (domain-specific) | TypeScript, Python, Go, Java, C# |
| Learning curve | Learn HCL | Use existing language skills |
| Abstraction | Modules | Functions, classes, packages |
| Testing | Terratest (Go), external | Native unit testing in chosen language |
| State management | State file, remote backends | Pulumi Cloud, self-managed backends |
| Provider ecosystem | Largest | Uses Terraform providers via bridge |
| IDE support | Moderate | Full (language-native) |

```python
# Pulumi example (Python)
import pulumi
import pulumi_aws as aws

vpc = aws.ec2.Vpc("main",
    cidr_block="10.0.0.0/16",
    tags={"Name": "production-vpc"})

for i in range(3):
    aws.ec2.Subnet(f"public-{i}",
        vpc_id=vpc.id,
        cidr_block=f"10.0.{i}.0/24")
```

Terraform is the safer choice for teams with diverse skill levels and for organisations that want a standardised, well-documented approach. Pulumi is a strong choice for teams of experienced developers who want to leverage their programming language expertise and use software engineering patterns (inheritance, composition, unit testing) for infrastructure code.

---

### Q7. How do you implement Terraform CI/CD pipelines?

**Answer:**

Terraform CI/CD automates the validate-plan-apply workflow, providing the same benefits (reproducibility, auditability, collaboration) that CI/CD provides for application code.

**Pull request pipeline** runs on every PR that modifies Terraform files:

```yaml
name: Terraform PR
on:
  pull_request:
    paths: ['infrastructure/**']

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
      - run: terraform fmt -check -recursive
      - run: terraform init -backend=false
      - run: terraform validate

  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: tfsec .
      - run: checkov -d .

  plan:
    needs: [validate, security-scan]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
      - run: terraform init
      - run: terraform plan -out=plan.tfplan
      - run: terraform show -no-color plan.tfplan > plan.txt
      - uses: actions/github-script@v7
        with:
          script: |
            const plan = require('fs').readFileSync('plan.txt', 'utf8');
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: '## Terraform Plan\n```\n' + plan + '\n```'
            });
```

**Apply pipeline** runs after PR merge:

```yaml
name: Terraform Apply
on:
  push:
    branches: [main]
    paths: ['infrastructure/**']

jobs:
  apply:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
      - uses: hashicorp/setup-terraform@v3
      - run: terraform init
      - run: terraform apply -auto-approve
```

**Tools like Atlantis and Spacelift** provide specialised Terraform CI/CD with features like automatic plan on PR, plan-level locking, approval workflows, and policy enforcement. These tools are often preferred over custom CI/CD pipelines because they handle Terraform-specific concerns like state locking and concurrent plan management.

**Best practices** include requiring plan review before apply, using `-auto-approve` only in automated pipelines (never interactively), storing the plan file and using it for apply (ensuring what was reviewed is what is applied), and restricting who can trigger apply (environment protection rules).

---

### Q8. How do you handle sensitive data in Terraform?

**Answer:**

Terraform configurations and state files frequently contain sensitive data (database passwords, API keys, certificates). Managing this data securely requires attention at multiple levels.

**Sensitive variables** can be marked as sensitive to prevent them from being displayed in plan output and logs:

```hcl
variable "db_password" {
  type      = string
  sensitive = true
}
```

However, sensitive values are still stored in the state file in plaintext. State file encryption (provided by the backend) is essential.

**External secret injection** retrieves secrets from external managers rather than storing them in Terraform configuration or state:

```hcl
# Retrieve secret from AWS Secrets Manager
data "aws_secretsmanager_secret_version" "db_password" {
  secret_id = "production/database/password"
}

resource "aws_db_instance" "main" {
  password = data.aws_secretsmanager_secret_version.db_password.secret_string
}
```

**Environment variables** can provide sensitive values without embedding them in configuration files. Terraform reads `TF_VAR_` prefixed environment variables:

```bash
export TF_VAR_db_password="supersecret"
terraform apply
```

**SOPS (Secrets OPerationS)** encrypts sensitive values in variable files so they can be stored in Git:

```yaml
# terraform.tfvars.sops.yaml (encrypted)
db_password: ENC[AES256_GCM,data:...,iv:...,tag:...]
```

**State file security** requires encrypted backends (S3 with SSE, Terraform Cloud), access control (IAM policies restricting who can read state), and audit logging (CloudTrail for S3 access).

**Generated secrets**: Rather than managing passwords in Terraform, generate them using the `random_password` resource and store them directly in a secrets manager:

```hcl
resource "random_password" "db" {
  length  = 32
  special = true
}

resource "aws_secretsmanager_secret_version" "db" {
  secret_id     = aws_secretsmanager_secret.db.id
  secret_string = random_password.db.result
}
```

---

### Q9. What are Terraform best practices for production use?

**Answer:**

Production Terraform usage requires discipline in code organisation, state management, and operational practices.

**Version pinning** for providers and modules prevents unexpected changes:

```hcl
terraform {
  required_version = ">= 1.7.0, < 2.0.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.40"
    }
  }
}
```

**Remote state with locking** is mandatory for team use. Never use local state files for shared infrastructure.

**Small, focused state files** reduce blast radius and improve performance. Rather than a single state file for all infrastructure, split by logical boundary (networking, compute, database, monitoring). Use `terraform_remote_state` data sources or outputs to share values between state files.

**Code review for all changes** through pull requests with plan output posted as comments. Reviewers should understand the plan before approving.

**Automated formatting and validation** in CI catches errors early: `terraform fmt -check`, `terraform validate`, `tflint`, `tfsec`, and `checkov`.

**Tagging strategy** ensures all resources are tagged for cost allocation, ownership, and compliance:

```hcl
locals {
  common_tags = {
    Environment = var.environment
    Team        = var.team
    ManagedBy   = "terraform"
    Repository  = "github.com/org/infra"
  }
}
```

**Import before recreate**: When refactoring, use `terraform state mv` and `terraform import` to move resources rather than destroying and recreating them, which causes downtime.

**Blast radius limitation**: Use `target` and `prevent_destroy` judiciously. Critical resources like databases should have lifecycle rules preventing accidental deletion:

```hcl
resource "aws_db_instance" "main" {
  lifecycle {
    prevent_destroy = true
  }
}
```

---

### Q10. How does Terraform handle dependencies between resources?

**Answer:**

Terraform automatically determines the order in which resources must be created, updated, or destroyed based on implicit and explicit dependencies. This dependency graph is a fundamental concept for understanding Terraform's behaviour.

**Implicit dependencies** are detected when one resource references another resource's attributes. Terraform analyses these references and builds a dependency graph:

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "public" {
  vpc_id     = aws_vpc.main.id  # Implicit dependency on VPC
  cidr_block = "10.0.1.0/24"
}
```

Terraform knows that `aws_subnet.public` depends on `aws_vpc.main` because it references `aws_vpc.main.id`. The VPC will be created first, and when destroying, the subnet will be destroyed first.

**Explicit dependencies** using `depends_on` are needed when the dependency is not expressed through attribute references:

```hcl
resource "aws_iam_role_policy" "app" {
  role   = aws_iam_role.app.name
  policy = data.aws_iam_policy_document.app.json
}

resource "aws_instance" "app" {
  ami           = "ami-abc123"
  instance_type = "t3.micro"
  depends_on    = [aws_iam_role_policy.app]
}
```

**Dependency graph visualisation** helps understand complex configurations:

```bash
terraform graph | dot -Tpng > graph.png
```

**Parallel execution**: Terraform creates resources in parallel when there are no dependencies between them. The `-parallelism` flag controls the maximum number of concurrent operations (default 10).

**Circular dependencies** are detected by Terraform and result in an error. They typically indicate a design problem that should be resolved by restructuring the configuration, often by using data sources or splitting resources.

**Cross-module dependencies** work through module outputs and inputs. When Module B uses an output from Module A as an input, Terraform understands the dependency and processes Module A first.
