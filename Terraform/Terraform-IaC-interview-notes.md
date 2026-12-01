# TERRAFORM & INFRASTRUCTURE AS CODE – INTERVIEW NOTES

**Target Roles:** DevOps Engineer | AWS Cloud Engineer | SRE | Platform Engineer  
**Experience Level:** 1–3 Years  
**Priority:** P1 – Essential

---

# 1. INFRASTRUCTURE AS CODE (IaC) FUNDAMENTALS

## What is Infrastructure as Code?

Infrastructure as Code (IaC) is the practice of creating, configuring and managing infrastructure using code instead of manually creating resources through a cloud console.

Examples:
- Creating AWS VPCs, EC2 instances and S3 buckets.
- Configuring Azure Virtual Networks and Virtual Machines.
- Managing Kubernetes infrastructure.
- Automating infrastructure provisioning.

**Benefits:**
- Automation and consistency.
- Repeatable infrastructure.
- Version control.
- Faster deployments.
- Reduced manual errors.
- Easier disaster recovery.
- Infrastructure changes can be reviewed before deployment.

## Imperative vs Declarative

| Imperative | Declarative |
|---|---|
| Defines how to perform a task | Defines the desired final state |
| Step-by-step instructions | Describes required resources |
| Focuses on execution | Focuses on desired outcome |
| Example: shell scripts | Example: Terraform |

## What is Terraform?

Terraform is an open-source Infrastructure as Code tool developed by HashiCorp. It allows us to provision and manage infrastructure across cloud providers using declarative configuration files written in HCL.

Common use cases:
- AWS infrastructure provisioning.
- Azure infrastructure provisioning.
- Networking and compute automation.
- Infrastructure lifecycle management.
- Reusable infrastructure modules.
- CI/CD infrastructure deployment.

## Terraform vs AWS CloudFormation

| Terraform | CloudFormation |
|---|---|
| Supports multiple providers | Primarily AWS-focused |
| Uses HCL | Uses YAML or JSON |
| Uses Terraform state | Uses CloudFormation stack state |
| Supports reusable modules | Supports nested stacks and modules |
| Open-source core | AWS-managed service |
| Can manage multi-cloud infrastructure | Designed for AWS infrastructure |

## Terraform vs Ansible

| Terraform | Ansible |
|---|---|
| Infrastructure provisioning | Configuration management and automation |
| Declarative | Primarily procedural task execution |
| Maintains state | Generally agentless and does not maintain Terraform-style infrastructure state |
| Creates cloud resources | Configures operating systems and applications |
| Example: Create EC2 | Example: Install Nginx |

Both can be used together: Terraform creates infrastructure, and Ansible configures the servers.

---

# 2. TERRAFORM ARCHITECTURE

## Important Terraform Components

| Component | Purpose |
|---|---|
| Terraform CLI | Executes Terraform commands |
| HCL | Configuration language |
| Provider | Communicates with cloud platforms and APIs |
| Resource | Creates and manages infrastructure |
| Data Source | Reads existing infrastructure information |
| State | Maps Terraform configuration to real resources |
| Module | Reusable Terraform configuration |
| Backend | Stores Terraform state |
| Provisioner | Executes scripts or commands during resource operations |

## How Terraform Works

```text
Terraform Configuration (.tf)
             |
             v
       Terraform CLI
             |
             v
       Initialize
             |
             v
      Provider Plugins
             |
             v
       Terraform Plan
             |
             v
       Terraform Apply
             |
             v
      Cloud Provider API
             |
             v
       AWS Infrastructure
             |
             v
       Terraform State
```

## What is a Provider?

A provider is a plugin that allows Terraform to communicate with an infrastructure platform or service.

Examples:
- AWS provider.
- AzureRM provider.
- Google Cloud provider.
- Kubernetes provider.
- GitHub provider.

## What is a Resource?

A resource represents an infrastructure object that Terraform manages.

Examples:
- `aws_instance`
- `aws_vpc`
- `aws_subnet`
- `aws_s3_bucket`
- `aws_security_group`

## What is a Data Source?

A data source retrieves information about existing infrastructure without creating or managing that object as a resource.

Example: Retrieve an existing AWS AMI.

```hcl
data "aws_ami" "ubuntu" {
  most_recent = true

  owners = ["099720109477"]

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }
}
```

Use it in a resource:

```hcl
resource "aws_instance" "web" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"
}
```

## Resource vs Data Source

| Resource | Data Source |
|---|---|
| Creates and manages infrastructure | Reads existing information |
| Can create, update and delete resources | Does not manage the lifecycle of the referenced object |
| `resource` block | `data` block |
| Example: Create VPC | Example: Read existing VPC |

## Desired State vs Actual State

- Desired state: What is defined in Terraform configuration.
- Actual state: What currently exists in the cloud provider.
- Terraform state: Terraform's record of managed resources and their attributes.

Terraform compares configuration, state and refreshed provider information to determine required changes.

---

# 3. TERRAFORM INSTALLATION AND CONFIGURATION

## Install Terraform

On Ubuntu, use the official HashiCorp installation instructions and package repository.

Verify installation:

```bash
terraform version
```

Configure AWS credentials using an approved method, such as AWS CLI profiles or IAM role-based authentication.

```bash
aws configure
aws sts get-caller-identity
```

**Production recommendation:** Prefer IAM roles, OIDC or other short-lived credentials instead of hardcoding AWS access keys.

## Terraform Project Structure

```text
terraform-project/
│
├── provider.tf
├── main.tf
├── variables.tf
├── outputs.tf
├── locals.tf
├── terraform.tfvars
├── versions.tf
├── backend.tf
└── modules/
    ├── vpc/
    └── ec2/
```

| File | Purpose |
|---|---|
| `provider.tf` | Provider configuration |
| `main.tf` | Main resources |
| `variables.tf` | Input variables |
| `outputs.tf` | Output values |
| `locals.tf` | Local expressions |
| `terraform.tfvars` | Variable values |
| `versions.tf` | Terraform and provider version constraints |
| `backend.tf` | Backend configuration |

Terraform loads all `.tf` files in a directory as one configuration. The file names are organizational conventions.

---

# 4. TERRAFORM WORKFLOW

## Important Terraform Commands

```bash
# Check Terraform version
terraform version

# Initialize working directory and download providers/modules
terraform init

# Format Terraform files
terraform fmt

# Validate configuration
terraform validate

# Preview infrastructure changes
terraform plan

# Apply infrastructure changes
terraform apply

# Apply without interactive approval (use carefully in automation)
terraform apply -auto-approve

# Destroy managed infrastructure
terraform destroy

# Show current state
terraform show

# List managed resources
terraform state list

# Output values
terraform output
```

## Terraform Workflow Explained

1. Write Terraform configuration.
2. Run `terraform init`.
3. Run `terraform fmt`.
4. Run `terraform validate`.
5. Run `terraform plan`.
6. Review the proposed changes.
7. Run `terraform apply`.
8. Verify infrastructure in the cloud.
9. Monitor state and infrastructure drift.

## Interview Question: Explain the Terraform workflow.

### Interviewer:

> Explain the Terraform workflow from writing code to deploying infrastructure.

### ✅ Answer

> First, I write infrastructure configuration using HCL.
>
> I run `terraform init` to initialize the working directory and download required providers and modules.
>
> Then I run `terraform fmt` and `terraform validate` to format and validate the configuration.
>
> I execute `terraform plan` to review the infrastructure changes Terraform intends to make.
>
> After reviewing the plan, I run `terraform apply` to provision the resources.
>
> Finally, I verify the infrastructure in AWS and ensure the Terraform state is updated correctly.

## Important Terraform Commands

| Command | Purpose |
|---|---|
| `terraform init` | Initialize configuration |
| `terraform fmt` | Format HCL |
| `terraform validate` | Validate configuration |
| `terraform plan` | Preview changes |
| `terraform apply` | Apply changes |
| `terraform destroy` | Destroy managed infrastructure |
| `terraform show` | Display state or plan |
| `terraform output` | Display outputs |
| `terraform providers` | Show provider requirements |
| `terraform graph` | Generate dependency graph |
| `terraform console` | Evaluate expressions |
| `terraform get` | Download and update modules |

**Important:** `terraform validate` checks configuration syntax and internal consistency. It does not guarantee that cloud resources can actually be created.

---

# 5. HCL – HOW TO WRITE TERRAFORM CODE

## What is HCL?

HCL (HashiCorp Configuration Language) is the configuration language used to write Terraform code.

Basic structure:

```hcl
block_type "label" "name" {
  argument = value
}
```

Example:

```hcl
resource "aws_s3_bucket" "example" {
  bucket = "my-unique-example-bucket"
}
```

Explanation:
- `resource` – Block type.
- `aws_s3_bucket` – Resource type.
- `example` – Terraform local resource name.
- `bucket` – Resource argument.
- String value – Bucket name.

## 5.1 Terraform Version and Provider

Create `versions.tf`:

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```

Create `provider.tf`:

```hcl
provider "aws" {
  region = "ap-south-1"
}
```

**Note:** Provider version constraints should be selected based on your project's tested compatibility. The example is illustrative; use an appropriate current provider version for new projects.

## 5.2 Resource Block

Create `main.tf`:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t3.micro"

  tags = {
    Name = "web-server"
    Env  = "dev"
  }
}
```

This creates an EC2 instance.

## 5.3 Variables

Create `variables.tf`:

```hcl
variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}

variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "dev"
}
```

Use variables in `main.tf`:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = var.instance_type

  tags = {
    Environment = var.environment
  }
}
```

## 5.4 Variable Values

Create `terraform.tfvars`:

```hcl
instance_type = "t3.small"
environment   = "qa"
```

Terraform automatically loads the standard `terraform.tfvars` file.

Other ways to provide values:

```bash
terraform plan -var="instance_type=t3.small"

terraform plan -var-file="qa.tfvars"
```

## 5.5 Outputs

Create `outputs.tf`:

```hcl
output "instance_id" {
  description = "EC2 instance ID"
  value       = aws_instance.web.id
}

output "public_ip" {
  description = "EC2 public IP"
  value       = aws_instance.web.public_ip
}
```

View outputs:

```bash
terraform output
terraform output public_ip
```

## 5.6 Locals

Locals define reusable expressions within a module.

```hcl
locals {
  project_name = "medyaan"
  environment  = "dev"

  common_tags = {
    Project = local.project_name
    Env     = local.environment
    Managed = "Terraform"
  }
}
```

Use them:

```hcl
resource "aws_s3_bucket" "app" {
  bucket = "medyaan-dev-app-bucket"

  tags = local.common_tags
}
```

## Variables vs Locals vs Outputs

| Variables | Locals | Outputs |
|---|---|---|
| Receive input values | Store reusable expressions | Expose values |
| `var.name` | `local.name` | `output` block |
| Configurable by user | Defined inside module | Displayed or consumed by parent module |

## 5.7 Expressions and Functions

Terraform supports expressions and built-in functions.

```hcl
locals {
  app_name = lower("MEDYAAN")
  full_name = join("-", ["app", "dev", "01"])
  app_list  = ["web", "api", "db"]
}
```

Common functions:

| Function | Purpose |
|---|---|
| `lower()` | Convert to lowercase |
| `upper()` | Convert to uppercase |
| `join()` | Join list elements |
| `split()` | Split string |
| `length()` | Return number of elements |
| `lookup()` | Get map value |
| `merge()` | Combine maps |
| `concat()` | Combine lists |
| `contains()` | Check list membership |
| `element()` | Retrieve list element |
| `file()` | Read a file |
| `templatefile()` | Render a template |
| `cidrsubnet()` | Calculate subnet CIDR |

## 5.8 Conditional Expressions

Syntax:

```hcl
condition ? true_value : false_value
```

Example:

```hcl
variable "environment" {
  type    = string
  default = "dev"
}

locals {
  instance_type = var.environment == "prod" ? "t3.medium" : "t3.micro"
}
```

## 5.9 count

`count` creates multiple instances of a resource using a numeric count.

```hcl
variable "instance_count" {
  default = 2
}

resource "aws_instance" "web" {
  count         = var.instance_count
  ami           = "ami-xxxxxxxx"
  instance_type = "t3.micro"

  tags = {
    Name = "web-${count.index}"
  }
}
```

Access an instance:

```hcl
aws_instance.web[0].id
```

## 5.10 for_each

`for_each` creates resources from a map or set of strings.

```hcl
variable "users" {
  default = {
    dev  = "developer"
    test = "tester"
  }
}

resource "aws_iam_user" "users" {
  for_each = var.users
  name     = each.value
}
```

Access a resource:

```hcl
aws_iam_user.users["dev"].arn
```

## count vs for_each

| count | for_each |
|---|---|
| Uses numeric count | Uses map or set |
| Uses index | Uses key |
| Good for similar identical resources | Good for resources with identifiable keys |
| Index changes can affect resource addresses | Stable keys generally reduce unnecessary replacement |

## 5.11 Dynamic Blocks

Dynamic blocks generate repeated nested configuration blocks.

Example:

```hcl
variable "ingress_rules" {
  default = [
    {
      port = 80
      cidr = ["10.0.0.0/16"]
    },
    {
      port = 443
      cidr = ["10.0.0.0/16"]
    }
  ]
}

resource "aws_security_group" "web" {
  name = "web-sg"

  dynamic "ingress" {
    for_each = var.ingress_rules

    content {
      from_port   = ingress.value.port
      to_port     = ingress.value.port
      protocol    = "tcp"
      cidr_blocks = ingress.value.cidr
    }
  }
}
```

**Use case:** Generate multiple ingress or egress rules without repeating the same nested block.

---

# 6. TERRAFORM DEPENDENCIES

## What is an Implicit Dependency?

Terraform automatically identifies dependencies when one resource references another resource's attribute.

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "public" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
}
```

The subnet depends on the VPC because it references `aws_vpc.main.id`.

## What is depends_on?

`depends_on` explicitly defines a dependency when Terraform cannot infer it from resource references.

```hcl
resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t3.micro"

  depends_on = [
    aws_security_group.web
  ]
}
```

Use it only when a real dependency exists that Terraform cannot infer.

## Implicit vs Explicit Dependency

| Implicit | Explicit |
|---|---|
| Inferred from references | Declared using `depends_on` |
| Preferred where possible | Used when required |
| Easier to maintain | Can make dependencies more complex |

---

# 7. TERRAFORM STATE MANAGEMENT

## What is Terraform State?

Terraform state is a record that maps Terraform configuration resources to real infrastructure objects.

Default local state file:

`terraform.tfstate`

It stores information such as:
- Resource IDs.
- Resource attributes.
- Dependencies and metadata.
- Provider-related resource information.

**Important:** State files can contain sensitive information, including passwords, tokens and other secrets.

## Why is State Important?

- Tracks managed resources.
- Helps Terraform determine required changes.
- Maps configuration to actual resources.
- Supports updates and deletions.
- Maintains resource metadata.

## Local vs Remote State

| Local State | Remote State |
|---|---|
| Stored locally | Stored in remote backend |
| Suitable for individual practice | Suitable for team collaboration |
| Risk of loss if not backed up | Can provide centralized storage and backup |
| Difficult to coordinate | Can support state locking |
| Example: local `terraform.tfstate` | Example: S3 backend |

## What is State Locking?

State locking prevents multiple Terraform operations from modifying the same state simultaneously.

Example:

Two engineers run `terraform apply` at the same time.

Without proper locking, concurrent operations can cause inconsistent state or infrastructure changes.

## What is State Drift?

State drift occurs when real infrastructure changes outside Terraform configuration.

Example:

Terraform manages an EC2 instance with `t3.micro`, but someone manually changes it to `t3.small` in AWS.

Terraform can detect the difference during a refresh-enabled plan.

## How to Detect Drift?

```bash
terraform plan
```

## What is Refresh?

Refresh updates Terraform's knowledge of real infrastructure attributes.

Modern workflow:

```bash
terraform plan -refresh-only
```

Review the plan, then apply the refresh-only operation if appropriate:

```bash
terraform apply -refresh-only
```

A normal `terraform plan` also refreshes managed resources by default unless refresh is disabled.

**Note:** Avoid relying on the legacy `terraform refresh` command.

## Important State Commands

```bash
# List resources
terraform state list

# Show a resource
terraform state show aws_instance.web

# Move a resource address
terraform state mv aws_instance.old aws_instance.new

# Remove resource from state without deleting infrastructure
terraform state rm aws_instance.web

# Pull remote state
terraform state pull

# Push state (dangerous; use only for controlled recovery)
terraform state push backup.tfstate

# Show current state
terraform show
```

## What is terraform import?

Import brings an existing infrastructure resource under Terraform management.

Example:

```bash
terraform import aws_instance.web i-0123456789abcdef0
```

**Important:** Import associates the existing object with a Terraform resource address in state. You must also write matching resource configuration.

## Import Block

Terraform also supports declarative imports.

```hcl
import {
  to = aws_instance.web
  id = "i-0123456789abcdef0"
}
```

Then:

```bash
terraform plan
terraform apply
```

## What is a moved block?

A `moved` block tells Terraform that a resource has changed its address without requiring it to be destroyed and recreated.

```hcl
moved {
  from = aws_instance.web
  to   = module.compute.aws_instance.web
}
```

Useful when refactoring resources into modules or renaming resource addresses.

## State Backup and Recovery

Before making state changes:

```bash
terraform state pull > state-backup.json
```

Recovery principles:
1. Stop concurrent Terraform operations.
2. Identify the correct backend and workspace.
3. Preserve a backup of the current state.
4. Check backend object version history if available.
5. Restore a known-good state only after verifying its relationship to real infrastructure.
6. Run a fresh plan and review carefully.

**Never manually edit state files unless following a carefully controlled recovery procedure.**

---

# 8. MODULES

## What is a Terraform Module?

A module is a collection of Terraform configuration files grouped together to create reusable infrastructure.

Types:
- Root module – Main working directory.
- Child module – Module called by another module.

## Why Use Modules?

- Code reusability.
- Standardization.
- Easier maintenance.
- Reduced duplication.
- Consistent infrastructure.
- Easier team collaboration.

## Module Structure

```text
terraform-project/
│
├── main.tf
├── variables.tf
├── outputs.tf
│
└── modules/
    ├── vpc/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    │
    └── ec2/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

## Example: Create a Child Module

`modules/ec2/variables.tf`

```hcl
variable "ami_id" {
  type = string
}

variable "instance_type" {
  type    = string
  default = "t3.micro"
}
```

`modules/ec2/main.tf`

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type
}
```

`modules/ec2/outputs.tf`

```hcl
output "instance_id" {
  value = aws_instance.web.id
}
```

Call the module from root `main.tf`:

```hcl
module "compute" {
  source        = "./modules/ec2"
  ami_id        = "ami-xxxxxxxx"
  instance_type = "t3.micro"
}
```

Access the output:

```hcl
output "ec2_id" {
  value = module.compute.instance_id
}
```

## Public vs Private Modules

| Public Module | Private Module |
|---|---|
| Shared through public registry or repository | Shared within an organization |
| Available to other users | Access-controlled |
| Example: Terraform Registry | Example: HCP Terraform private registry or private Git repository |

## Module Versioning

For a registry module:

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.0.0"
}
```

For Git-based modules, use a release tag or commit reference.

**Best practice:** Pin and test module versions instead of automatically using the latest version in production.

## Module Dependencies

Modules can depend on resources or outputs from other modules.

```hcl
module "vpc" {
  source = "./modules/vpc"
}

module "compute" {
  source  = "./modules/ec2"
  vpc_id  = module.vpc.vpc_id
}
```

The output reference establishes a dependency.

## Module Testing

Common testing approaches:
- `terraform fmt`
- `terraform validate`
- `terraform plan`
- `terraform test`
- Terratest.
- Static code scanning.
- Integration testing in a temporary environment.

---

# 9. BACKENDS AND REMOTE STATE

## What is a Terraform Backend?

A backend determines where Terraform stores its state and how state operations are handled.

Examples:
- Local backend.
- S3 backend.
- HCP Terraform remote backend.

## Why Use a Remote Backend?

- Centralized state.
- Team collaboration.
- State backup and versioning.
- State locking where supported.
- Controlled access.
- Better CI/CD integration.

## S3 Remote Backend

Example `backend.tf`:

```hcl
terraform {
  backend "s3" {
    bucket       = "company-terraform-state"
    key          = "dev/network/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

**Important prerequisites:**
- Create the S3 bucket before initializing the backend.
- Enable S3 bucket versioning.
- Configure encryption.
- Restrict bucket access.
- Use IAM roles and least-privilege policies.
- Enable native S3 lockfile support using `use_lockfile = true` with a compatible Terraform version.

## S3 Locking: DynamoDB vs S3 Lockfile

Historically, S3 backends commonly used DynamoDB tables for state locking.

Current S3 backend configuration supports native S3 lockfiles:

```hcl
use_lockfile = true
```

| DynamoDB Locking | S3 Native Lockfile |
|---|---|
| Uses a DynamoDB table | Uses an S3 lock object |
| Legacy locking approach | Preferred modern S3 backend approach |
| Requires separate DynamoDB resource | Does not require a separate lock table |
| Existing setups may still use it | Requires compatible Terraform version |

DynamoDB-based locking is deprecated in current Terraform S3 backend guidance. For new configurations, prefer native S3 lockfiles. Follow the official migration procedure when moving an existing backend.

## Initialize Backend

```bash
terraform init
```

When changing backend configuration:

```bash
terraform init -reconfigure
```

To migrate existing state to the new backend:

```bash
terraform init -migrate-state
```

**Difference:**
- `-reconfigure`: Reconfigure backend without automatically migrating existing state.
- `-migrate-state`: Migrate existing state to the new backend configuration.

## Backend Configuration Limitation

Backend configuration cannot use normal Terraform input variables, locals or resource references.

Use partial backend configuration or `-backend-config` files for environment-specific values.

Never place backend credentials directly in configuration files.

---

# 10. TERRAFORM WORKSPACES AND ENVIRONMENTS

## What is a Workspace?

A Terraform workspace provides separate state instances for the same configuration.

```bash
# List workspaces
terraform workspace list

# Create workspace
terraform workspace new dev

# Switch workspace
terraform workspace select dev

# Show current workspace
terraform workspace show

# Delete workspace
terraform workspace delete dev
```

Use workspace-aware naming:

```hcl
locals {
  environment = terraform.workspace
}
```

## Workspace vs Separate Environment Configuration

| Workspaces | Separate Configurations/State |
|---|---|
| Same configuration with different state | Separate configuration and state boundaries |
| Useful for similar environments | Better for different infrastructure requirements |
| Easy to create | More explicit separation |
| Shared configuration can be risky if environments differ greatly | Better isolation for production |

**Production recommendation:** Use clearly separated state and access boundaries for development, QA and production. Workspaces alone are not a security boundary.

Example:

```text
terraform/
│
├── modules/
│   ├── vpc/
│   └── ec2/
│
└── environments/
    ├── dev/
    ├── qa/
    └── prod/
```

---

# 11. ADVANCED TERRAFORM

## 11.1 Lifecycle Rules

The `lifecycle` block controls how Terraform handles resource changes.

### create_before_destroy

Creates a replacement resource before destroying the old one, where supported.

```hcl
resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t3.micro"

  lifecycle {
    create_before_destroy = true
  }
}
```

### prevent_destroy

Prevents Terraform from destroying a resource while this lifecycle rule remains in configuration.

```hcl
resource "aws_db_instance" "database" {
  # Database configuration

  lifecycle {
    prevent_destroy = true
  }
}
```

### ignore_changes

Tells Terraform to ignore changes to selected attributes after creation.

```hcl
resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t3.micro"

  lifecycle {
    ignore_changes = [tags]
  }
}
```

Use it carefully. It can hide configuration drift.

## 11.2 Provisioners

Provisioners execute scripts or commands during resource creation or destruction.

Types:
- `local-exec`
- `remote-exec`
- `file`

Example:

```hcl
resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t3.micro"

  provisioner "local-exec" {
    command = "echo EC2 created"
  }
}
```

**Why should we avoid provisioners where possible?**

### Interviewer:

> Why are Terraform provisioners generally discouraged?

### ✅ Answer

> Provisioners execute commands during resource lifecycle operations and can make deployments difficult to reproduce.
>
> They may also fail after infrastructure has already been created.
>
> I prefer cloud-init, user data, configuration management tools such as Ansible or dedicated deployment pipelines.
>
> I use provisioners only when there is no suitable alternative.

## 11.3 Provider Aliases

Provider aliases allow multiple configurations of the same provider.

```hcl
provider "aws" {
  region = "ap-south-1"
}

provider "aws" {
  alias  = "mumbai"
  region = "ap-south-1"
}

provider "aws" {
  alias  = "virginia"
  region = "us-east-1"
}
```

Use an alias:

```hcl
resource "aws_s3_bucket" "backup" {
  provider = aws.virginia
  bucket   = "my-backup-bucket-example"
}
```

For a real multi-region setup, configure the aliases with the correct target regions.

## 11.4 Multiple AWS Accounts

Use separate AWS profiles or assume-role configurations.

Example:

```hcl
provider "aws" {
  region = "ap-south-1"

  assume_role {
    role_arn = "arn:aws:iam::123456789012:role/TerraformRole"
  }
}
```

For multiple accounts, define separate provider configurations and aliases with appropriate roles.

## 11.5 Version Constraints

```hcl
terraform {
  required_version = ">= 1.5.0, < 2.0.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```

Common operators:

| Operator | Meaning |
|---|---|
| `=` | Exact version |
| `>=` | Greater than or equal |
| `<=` | Less than or equal |
| `~>` | Pessimistic version constraint |

`terraform.lock.hcl` records selected provider versions and checksums.

```bash
terraform init
terraform init -upgrade
```

Use `-upgrade` deliberately after reviewing provider changes.

## 11.6 Check Blocks

Check blocks allow validation of conditions and can report warnings when checks fail.

```hcl
check "instance_type" {
  assert {
    condition     = var.instance_type != ""
    error_message = "Instance type must not be empty."
  }
}
```

## 11.7 Testing and Policy as Code

Testing tools and approaches:
- `terraform validate` – Configuration validation.
- `terraform plan` – Review proposed changes.
- `terraform test` – Test Terraform configurations.
- Terratest – Infrastructure testing using Go.
- Checkov – Infrastructure security scanning.
- TFLint – Terraform linting.
- OPA / Sentinel – Policy as code.

**Policy as Code:** Enforces organizational rules automatically.

Example policies:
- Production resources must have required tags.
- Public access to S3 buckets is restricted.
- Only approved instance types are allowed.
- Encryption must be enabled.

---

# 12. TERRAFORM SECURITY

## Why is Terraform State Sensitive?

Terraform state may contain:
- Database passwords.
- API tokens.
- Access credentials.
- Resource attributes.
- Infrastructure details.

Marking a variable as sensitive hides it from normal CLI output in supported contexts, but does not automatically encrypt or remove it from state.

## Sensitive Variables

```hcl
variable "db_password" {
  description = "Database password"
  type        = string
  sensitive   = true
}
```

Use it:

```hcl
resource "aws_db_instance" "database" {
  # Other required configuration

  password = var.db_password
}
```

Pass sensitive values through a secure secret-management mechanism, not committed `.tfvars` files.

## Terraform Security Best Practices

1. Never hardcode AWS access keys.
2. Use IAM roles and least privilege.
3. Encrypt remote state.
4. Enable S3 versioning.
5. Restrict state access.
6. Protect state locking.
7. Never commit state files or secrets to Git.
8. Use `.gitignore`.
9. Scan Terraform code for security issues.
10. Use separate production permissions.
11. Review plans before applying.
12. Use short-lived credentials and OIDC in CI/CD.
13. Keep provider versions controlled.
14. Enable audit logging.

## Terraform .gitignore

```gitignore
# State files
*.tfstate
*.tfstate.*

# Variable files containing secrets
*.tfvars
*.tfvars.json

# Terraform working directory
.terraform/

# Crash logs
crash.log
crash.*.log

# Local override files
override.tf
override.tf.json
*_override.tf
*_override.tf.json

# Sensitive plan files
*.tfplan
```

**Note:** If your team maintains safe, non-secret `.tfvars` files or intentionally tracks provider lock files, adjust the ignore rules accordingly. Commit `terraform.lock.hcl` to version control.

---

# 13. TERRAFORM CLOUD / HCP TERRAFORM

## What is HCP Terraform?

HCP Terraform is HashiCorp's managed Terraform platform for collaboration and infrastructure lifecycle management.

Features:
- Remote execution.
- Remote state management.
- State locking.
- Workspace management.
- Variable management.
- Team access control.
- Run history.
- Policy enforcement.
- Private module registry.

## Terraform CLI vs HCP Terraform

| Terraform CLI | HCP Terraform |
|---|---|
| Runs locally or in CI/CD | Managed platform |
| Local or configured remote backend | Managed workspace and remote state capabilities |
| User manages execution environment | Supports managed remote execution |
| Team collaboration requires additional setup | Provides collaboration features |

---

# 14. TERRAFORM CI/CD INTEGRATION

## Typical Terraform Pipeline

```text
Developer Push
      |
      v
GitHub Repository
      |
      v
CI/CD Pipeline
      |
      v
terraform init
      |
      v
terraform fmt -check
      |
      v
terraform validate
      |
      v
terraform plan
      |
      v
Plan Review / Approval
      |
      v
terraform apply
      |
      v
AWS Infrastructure
```

## Sample GitHub Actions Terraform Pipeline

Create:

`.github/workflows/terraform.yml`

```yaml
name: Terraform CI

on:
  pull_request:
    paths:
      - 'terraform/**'
  push:
    branches: [main]
    paths:
      - 'terraform/**'

permissions:
  contents: read

jobs:
  terraform:
    runs-on: ubuntu-latest

    defaults:
      run:
        working-directory: terraform

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3

      - name: Initialize
        run: terraform init -input=false

      - name: Format Check
        run: terraform fmt -check -recursive

      - name: Validate
        run: terraform validate

      - name: Plan
        run: terraform plan -input=false
```

**Production considerations:**
- Configure AWS authentication using GitHub OIDC and IAM role assumption.
- Use a remote backend.
- Protect production environments.
- Store sensitive variables securely.
- Save and review the exact plan intended for deployment.
- Apply only an approved plan artifact.
- Restrict who can approve and deploy production changes.
- Serialize operations against the same state.

---

# 15. TERRAFORM TROUBLESHOOTING SCENARIOS

# SCENARIO 1: TERRAFORM STATE LOCK ERROR

### Interviewer:

> You run terraform apply and receive a state lock error. What will you do?

### ✅ Answer

> First, I check whether another Terraform operation is currently running against the same state.
>
> I identify the lock details and verify whether the operation is active or the lock is stale.
>
> If another operation is running, I wait for it to finish.
>
> If the lock is genuinely stale, I follow the team's recovery process and use `terraform force-unlock` only after verifying the lock ID and confirming no active operation exists.
>
> Finally, I run a fresh plan before applying changes.

```bash
terraform plan

# Only after confirming a stale lock:
terraform force-unlock <LOCK_ID>
```

**Important:** Never force-unlock a state while another Terraform operation is active.

# SCENARIO 2: RESOURCE ALREADY EXISTS

### Interviewer:

> Terraform is trying to create an S3 bucket, but AWS says the bucket already exists. What will you do?

### ✅ Answer

> First, I check whether the bucket belongs to the same AWS account and whether it should be managed by this Terraform configuration.
>
> If it is an existing resource that we want Terraform to manage, I define the matching resource configuration and import it into state.
>
> I run a plan and verify that Terraform will not unexpectedly replace or modify it.
>
> If the resource belongs to another owner, I choose a different unique resource name.

```bash
terraform import aws_s3_bucket.app existing-bucket-name

terraform plan
```

# SCENARIO 3: PROVIDER AUTHENTICATION FAILURE

### Interviewer:

> Terraform fails with AWS credentials or authentication errors. How will you troubleshoot it?

### ✅ Answer

> First, I verify the AWS identity and credentials available to the Terraform execution environment.
>
> I check the active AWS profile, environment variables, IAM role and assumed-role permissions.
>
> I verify that the identity has permission to perform the required AWS operations.
>
> In CI/CD, I check OIDC trust policies or role-assumption configuration.
>
> After correcting authentication, I rerun Terraform initialization and planning.

```bash
aws sts get-caller-identity
aws configure list
terraform plan
```

# SCENARIO 4: TERRAFORM PLAN SHOWS UNEXPECTED CHANGES

### Interviewer:

> Terraform plan shows that an EC2 instance will be replaced unexpectedly. What will you check?

### ✅ Answer

> First, I inspect the detailed plan to identify which attribute is causing the replacement.
>
> I check whether the attribute requires replacement, whether someone changed the resource manually and whether the AMI, subnet or configuration has changed.
>
> I compare the Terraform configuration with the current infrastructure and state.
>
> If the change is unexpected, I do not apply immediately. I investigate the root cause and correct the configuration or state mapping.
>
> Then I generate and review a fresh plan.

```bash
terraform plan
terraform show
terraform state show aws_instance.web
```

# SCENARIO 5: STATE DRIFT DETECTED

### Interviewer:

> Someone manually changed an EC2 instance through the AWS console. How will Terraform detect and handle it?

### ✅ Answer

> Terraform refreshes managed resource information during planning and compares the actual infrastructure with the configuration.
>
> I run `terraform plan` to identify the drift.
>
> If the manual change is not intended, I allow Terraform to restore the declared configuration.
>
> If the change is intentional, I update the Terraform configuration to match the approved desired state.
>
> I then verify that the plan reflects the expected result.

# SCENARIO 6: DEPENDENCY CYCLE ERROR

### Interviewer:

> Terraform reports a dependency cycle. What does it mean and how will you resolve it?

### ✅ Answer

> A dependency cycle occurs when resources depend on each other in a circular manner.
>
> I inspect the resource references and `depends_on` declarations to identify the cycle.
>
> I redesign the dependencies so that resources are created in a valid order.
>
> I avoid unnecessary explicit dependencies and use resource outputs and references correctly.
>
> Finally, I run `terraform validate` and `terraform plan`.

# SCENARIO 7: MODULE SOURCE ERROR

### Interviewer:

> Terraform fails because it cannot download a module. What will you check?

### ✅ Answer

> First, I verify the module source path or registry address.
>
> I check the module version, Git repository access, network connectivity and authentication.
>
> I also check whether the module source has changed and whether initialization is using the correct configuration.
>
> After fixing the source or access issue, I run `terraform init` again.

```bash
terraform init
terraform get
```

# SCENARIO 8: BACKEND INITIALIZATION ERROR

### Interviewer:

> Terraform fails during initialization because it cannot access the S3 backend. How will you troubleshoot it?

### ✅ Answer

> First, I check the backend bucket name, AWS region and state key.
>
> I verify that the S3 bucket exists and that the Terraform execution identity has the required permissions.
>
> I check bucket encryption, access policies and lockfile permissions.
>
> If the backend configuration has changed, I use the appropriate initialization option after verifying the migration requirement.
>
> Finally, I confirm that Terraform can access the correct state.

```bash
aws sts get-caller-identity
terraform init
terraform init -reconfigure
```

# SCENARIO 9: TERRAFORM APPLY FAILED

### Interviewer:

> Terraform apply failed halfway through creating infrastructure. What will you do?

### ✅ Answer

> First, I inspect the error output and identify which resource operation failed.
>
> I check the AWS resource status, permissions, quotas and dependencies.
>
> Terraform may already have created some resources, and successful operations may be recorded in state.
>
> I inspect the state and actual infrastructure before retrying.
>
> After correcting the root cause, I run a fresh plan and apply the required changes.
>
> I avoid manually deleting resources or editing state without understanding the impact.

# SCENARIO 10: RESOURCE REPLACEMENT UNEXPECTEDLY TRIGGERED

### Interviewer:

> Terraform wants to destroy and recreate an existing resource. How will you investigate?

### ✅ Answer

> I inspect the plan and identify the attribute marked as requiring replacement.
>
> I review provider documentation to understand whether that attribute is immutable.
>
> I check for manual changes, incorrect resource references and changes in configuration.
>
> If replacement is unnecessary, I correct the configuration or resource mapping.
>
> If replacement is required, I plan a safe migration with backups, availability and rollback considerations.

# SCENARIO 11: STATE FILE MISSING OR CORRUPTED

### Interviewer:

> Your Terraform state file is missing or corrupted. What will you do?

### ✅ Answer

> First, I stop all Terraform operations to avoid further state changes.
>
> I identify whether the backend is local or remote.
>
> For remote S3 state, I check S3 object version history and recover a verified backup if required.
>
> If the state cannot be recovered, I identify the existing infrastructure and carefully import the resources into Terraform state.
>
> Finally, I run a plan and validate every resource mapping before making further changes.

# SCENARIO 12: CONCURRENT PIPELINE EXECUTION

### Interviewer:

> Two CI/CD pipelines are trying to deploy infrastructure using the same Terraform state. What can happen?

### ✅ Answer

> Concurrent operations can cause conflicting infrastructure changes or state inconsistencies.
>
> I configure a remote backend with state locking and ensure that only one operation modifies a particular state at a time.
>
> I also configure pipeline concurrency controls so deployments targeting the same environment are serialized.
>
> Finally, I verify that the state and infrastructure remain consistent.

# SCENARIO 13: TERRAFORM DESTROY FAILS

### Interviewer:

> Terraform destroy fails while deleting a resource. How will you troubleshoot it?

### ✅ Answer

> First, I inspect the error message and identify the resource that failed.
>
> I check whether the resource has dependencies, deletion protection, `prevent_destroy`, or cloud-side restrictions.
>
> I verify whether the resource is still required by other infrastructure.
>
> After addressing the dependency or protection issue, I run a fresh plan and proceed with the approved destruction.
>
> I verify that no unintended resources are deleted.

---

# 16. PRACTICAL TERRAFORM PROJECTS

## PROJECT 1: CREATE AN AWS VPC

**Objective:** Create a VPC with public and private subnets.

Architecture:

```text
                  Internet
                     |
              Internet Gateway
                     |
                  VPC
             10.0.0.0/16
                     |
          -----------------------
          |                     |
     Public Subnet         Private Subnet
      10.0.1.0/24           10.0.2.0/24
          |                     |
       EC2 Web                EC2 App
          |                     |
          -------- NAT Gateway --
```

Core Terraform code:

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"

  tags = {
    Name = "dev-vpc"
  }
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  map_public_ip_on_launch = true

  tags = {
    Name = "public-subnet"
  }
}

resource "aws_subnet" "private" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.2.0/24"

  tags = {
    Name = "private-subnet"
  }
}
```

**Tasks:**
- Create an Internet Gateway.
- Configure public route table.
- Create a NAT Gateway if private subnet outbound internet is required.
- Configure private route table.
- Associate route tables with subnets.
- Configure security groups.

## PROJECT 2: DEPLOY EC2 USING TERRAFORM

**Objective:** Provision an EC2 instance with configurable variables.

```hcl
resource "aws_instance" "web" {
  ami                    = var.ami_id
  instance_type          = var.instance_type
  subnet_id              = var.subnet_id
  vpc_security_group_ids = [var.security_group_id]

  tags = {
    Name = "terraform-web"
    Env  = var.environment
  }
}
```

**Tasks:**
- Create variables for AMI and instance type.
- Configure security groups.
- Output instance ID and private IP.
- Test SSH access through an approved path.
- Destroy resources after testing.

## PROJECT 3: CREATE AN APPLICATION LOAD BALANCER

**Objective:** Deploy an ALB and connect it to EC2 instances.

Components:
- Application Load Balancer.
- Public subnets in multiple Availability Zones.
- Target group.
- Listener.
- Security groups.
- EC2 backend instances.

**Tasks:**
- Create ALB.
- Create target group.
- Register EC2 instances.
- Configure HTTP/HTTPS listener.
- Configure health checks.
- Verify traffic distribution.

## PROJECT 4: CREATE RDS DATABASE

**Objective:** Deploy an RDS database in private subnets.

Components:
- DB subnet group.
- RDS instance.
- Database security group.
- Private subnets.
- Encryption.
- Automated backups.

**Tasks:**
- Create private subnet group.
- Deploy database.
- Restrict database access to the application security group.
- Enable encryption and backups.
- Test connectivity from an application instance.

**Important:** Do not expose a production database publicly. Use a secure secret-management approach for database credentials.

## PROJECT 5: S3 REMOTE BACKEND

**Objective:** Configure centralized Terraform state storage.

Components:
- S3 bucket.
- Versioning.
- Encryption.
- Restricted IAM permissions.
- Native S3 state lockfile.

Backend configuration:

```hcl
terraform {
  backend "s3" {
    bucket       = "company-terraform-state"
    key          = "dev/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

**Tasks:**
- Create the backend bucket separately.
- Enable versioning and encryption.
- Configure IAM permissions.
- Initialize the backend.
- Verify state storage.
- Test locking with controlled concurrent operations.

## PROJECT 6: CREATE REUSABLE MODULES

**Objective:** Build reusable networking and compute modules.

```text
terraform/
│
├── main.tf
├── variables.tf
├── outputs.tf
│
└── modules/
    ├── vpc/
    ├── security-group/
    ├── ec2/
    └── alb/
```

**Tasks:**
- Create VPC module.
- Create EC2 module.
- Define input variables.
- Export outputs.
- Call modules from root configuration.
- Test modules independently.

## PROJECT 7: THREE-TIER ARCHITECTURE

**Objective:** Deploy a production-style three-tier application.

```text
                 Internet
                    |
                   ALB
                    |
             Public Subnets
                    |
              Web / App Tier
                    |
             Private Subnets
                    |
               Database Tier
                    |
                   RDS
```

Components:
- VPC.
- Public and private subnets.
- Internet Gateway.
- NAT Gateway where required.
- Application Load Balancer.
- EC2 Auto Scaling Group.
- RDS database.
- Security groups.
- CloudWatch monitoring.

**Tasks:**
- Create infrastructure using Terraform modules.
- Restrict network access between tiers.
- Enable health checks and scaling.
- Configure monitoring.
- Store Terraform state remotely.
- Test deployment and recovery.

## PROJECT 8: DEV, QA AND PRODUCTION ENVIRONMENTS

**Objective:** Deploy the same infrastructure configuration across multiple environments.

```text
terraform/
│
├── modules/
│   ├── vpc/
│   └── ec2/
│
└── environments/
    ├── dev/
    │   ├── main.tf
    │   └── terraform.tfvars
    │
    ├── qa/
    │   ├── main.tf
    │   └── terraform.tfvars
    │
    └── prod/
        ├── main.tf
        └── terraform.tfvars
```

Example variable values:

`dev/terraform.tfvars`

```hcl
environment   = "dev"
instance_type = "t3.micro"
```

`prod/terraform.tfvars`

```hcl
environment   = "prod"
instance_type = "t3.medium"
```

**Tasks:**
- Reuse modules.
- Use separate state for each environment.
- Configure separate IAM permissions.
- Use separate backend keys or isolated state locations.
- Require approvals for production deployment.
- Avoid accidental production destruction.

---

# 17. TERRAFORM BEST PRACTICES

1. Use reusable modules.
2. Keep configuration organized.
3. Use variables instead of hardcoding values.
4. Use remote state for team environments.
5. Enable state locking.
6. Enable backend encryption and versioning.
7. Commit `terraform.lock.hcl`.
8. Pin Terraform and provider versions.
9. Use least-privilege IAM permissions.
10. Never commit secrets or state files.
11. Always review `terraform plan`.
12. Avoid unnecessary provisioners.
13. Use `for_each` when resources have stable keys.
14. Use lifecycle rules carefully.
15. Separate development, QA and production states.
16. Use CI/CD for repeatable deployments.
17. Add code scanning and policy checks.
18. Test changes before production deployment.
19. Back up state before recovery operations.
20. Document infrastructure changes.

---

# 18. QUICK REVISION CHEAT SHEET

| Topic | Remember |
|---|---|
| IaC | Manage infrastructure through code |
| Terraform | Declarative IaC tool |
| HCL | Terraform configuration language |
| Provider | Connects Terraform to platforms |
| Resource | Creates and manages infrastructure |
| Data Source | Reads existing infrastructure |
| State | Maps configuration to managed resources |
| Module | Reusable Terraform configuration |
| Backend | Stores state |
| `terraform init` | Initialize |
| `terraform fmt` | Format |
| `terraform validate` | Validate |
| `terraform plan` | Preview |
| `terraform apply` | Deploy |
| `terraform destroy` | Delete managed resources |
| `terraform.tfstate` | State file |
| `terraform.lock.hcl` | Provider dependency lock file |
| `count` | Create resources by number |
| `for_each` | Create resources by map/set |
| `depends_on` | Explicit dependency |
| `locals` | Reusable expressions |
| `outputs` | Export values |
| `terraform import` | Import existing resources into state |
| `terraform state mv` | Move resource address |
| `terraform state rm` | Remove state association |
| `terraform force-unlock` | Remove verified stale lock |
| `lifecycle` | Control resource lifecycle behavior |
| `prevent_destroy` | Block destruction while configured |
| `create_before_destroy` | Create replacement first |
| `ignore_changes` | Ignore selected attribute changes |
| S3 Backend | Remote state storage |
| S3 Lockfile | Native S3 state locking |
| DynamoDB Locking | Legacy S3 backend locking approach |
| Workspace | Separate state instance |
| HCP Terraform | Managed Terraform collaboration platform |
| OIDC | Short-lived identity federation for CI/CD |

---

# 19. INTERVIEW TROUBLESHOOTING FRAMEWORK

For any Terraform production issue, follow this approach:

1. **Understand:** Identify the failed resource or Terraform operation.
2. **Inspect:** Check the error message, configuration and execution logs.
3. **Check State:** Verify backend, workspace, state and resource mapping.
4. **Check Provider:** Verify credentials, provider version and permissions.
5. **Review Plan:** Understand exactly what Terraform wants to change.
6. **Identify Root Cause:** Check drift, dependencies, configuration and cloud API errors.
7. **Protect:** Back up state and avoid destructive operations.
8. **Resolve:** Correct the configuration or infrastructure issue.
9. **Verify:** Run a fresh plan and apply only approved changes.
10. **Prevent:** Add validation, locking, CI/CD approvals and monitoring.

## FINAL INTERVIEW PREPARATION CHECKLIST

- [ ] Understand IaC and Terraform architecture.
- [ ] Explain Terraform vs CloudFormation and Ansible.
- [ ] Understand providers, resources and data sources.
- [ ] Practise init, fmt, validate, plan, apply and destroy.
- [ ] Write HCL resources independently.
- [ ] Understand variables, outputs and locals.
- [ ] Practise functions and conditional expressions.
- [ ] Understand count, for_each and dynamic blocks.
- [ ] Understand Terraform state and drift.
- [ ] Practise import, state mv and state rm.
- [ ] Understand remote S3 backend and state locking.
- [ ] Understand modules and module versioning.
- [ ] Understand workspaces and environment separation.
- [ ] Learn lifecycle and depends_on.
- [ ] Understand provider aliases and multiple AWS accounts.
- [ ] Learn Terraform security best practices.
- [ ] Understand CI/CD integration.
- [ ] Practise troubleshooting failed plans and applies.
- [ ] Complete the VPC, EC2 and remote backend projects.
- [ ] Build reusable modules and a three-tier architecture.

**Interview goal:** Be able to independently write Terraform code, provision AWS infrastructure, manage state securely, build reusable modules, integrate Terraform into CI/CD and troubleshoot infrastructure changes safely.