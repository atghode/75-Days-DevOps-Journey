# Day 33 – Terraform: Providers, Resources and Variables

## 77-Day DevOps Challenge

- **Day:** 33/77
- **Topic:** Terraform – Providers, Resources and Variables
- **Category:** Infrastructure as Code (IaC)
- **Cloud Platform:** AWS
- **Environment:** RHEL 9 / AWS
- **Difficulty:** Beginner

---

## 1. Introduction

Today, I continued my Terraform learning journey by understanding how to provision and manage AWS infrastructure using providers, resources and input variables.

The main objective was to create reusable Terraform configurations instead of hardcoding infrastructure values.

---

## 2. Learning Objectives

- Understand Terraform providers.
- Configure the AWS provider.
- Understand provider version constraints.
- Create AWS resources using Terraform.
- Understand input variables and data types.
- Use Terraform variable files.
- Understand variable precedence.
- Configure output values.
- Understand resource dependencies.
- Manage infrastructure using Terraform commands.

---

## 3. Terraform Providers

A provider is a plugin that allows Terraform to communicate with external platforms and services.

### Common Terraform Providers

| Provider | Purpose |
|----------|---------|
| AWS | EC2, S3, VPC and RDS |
| Azure | Virtual Machines and Storage |
| Google Cloud | Compute Engine and Cloud Storage |
| VMware vSphere | Virtual Machines and Datastores |
| Kubernetes | Kubernetes resources |
| Docker | Containers, images and networks |

### AWS Provider Configuration

```hcl
provider "aws" {
  region = "ap-south-1"
}
```

### Provider Version Constraint

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}
```

### Key Takeaways

- Providers connect Terraform to external platforms.
- `terraform init` installs the required providers.
- Version constraints help maintain compatibility.
- AWS credentials should never be hardcoded in Terraform files.

---

## 4. Terraform Resources

A resource represents an infrastructure component that Terraform creates, manages or destroys.

### Resource Syntax

```hcl
resource "resource_type" "resource_name" {
  argument = value
}
```

### EC2 Resource Example

```hcl
resource "aws_instance" "web_server" {
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = {
    Name        = var.instance_name
    Environment = var.environment
  }
}
```

### Resource Components

| Component | Description |
|-----------|-------------|
| resource | Resource declaration |
| aws_instance | Resource type |
| web_server | Local resource name |
| ami | Amazon Machine Image ID |
| instance_type | EC2 instance size |
| tags | Resource identification |

### Common AWS Resources

| Resource | Purpose |
|----------|---------|
| `aws_instance` | EC2 instance |
| `aws_s3_bucket` | S3 bucket |
| `aws_vpc` | Virtual Private Cloud |
| `aws_subnet` | Subnet |
| `aws_security_group` | Security group |
| `aws_ebs_volume` | EBS volume |
| `aws_db_instance` | RDS database |

---

## 5. Terraform Input Variables

Input variables allow us to provide reusable values to Terraform configurations.

### Benefits

- Avoid hardcoding values.
- Improve code reusability.
- Simplify infrastructure changes.
- Support multiple environments.
- Improve maintainability.

### Variable Declaration

```hcl
variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}
```

### Variable Reference

```hcl
instance_type = var.instance_type
```

---

## 6. Terraform Variable Data Types

### String

```hcl
variable "aws_region" {
  type    = string
  default = "ap-south-1"
}
```

### Number

```hcl
variable "volume_size" {
  type    = number
  default = 20
}
```

### Boolean

```hcl
variable "monitoring" {
  type    = bool
  default = true
}
```

### List

```hcl
variable "availability_zones" {
  type = list(string)

  default = [
    "ap-south-1a",
    "ap-south-1b"
  ]
}
```

### Map

```hcl
variable "tags" {
  type = map(string)

  default = {
    Environment = "Dev"
    Project     = "Terraform"
    Owner       = "DevOps"
  }
}
```

### Variable Type Summary

| Data Type | Example |
|-----------|---------|
| string | `"t3.micro"` |
| number | `20` |
| bool | `true` |
| list | `["a", "b"]` |
| map | `{ Environment = "Dev" }` |
| set | Unique collection of values |
| object | Structured attributes |

---

## 7. Terraform Practical Project

### Project Objective

Provision an AWS EC2 instance using Terraform providers, resources, variables and outputs.

### Project Structure

```text
day-33-terraform/
├── providers.tf
├── main.tf
├── variables.tf
├── terraform.tfvars
├── outputs.tf
└── .gitignore
```

### Step 1: Verify Terraform and AWS CLI

```bash
terraform version
aws --version
aws sts get-caller-identity
```

### Step 2: Create Project Directory

```bash
mkdir -p day-33-terraform
cd day-33-terraform

touch providers.tf main.tf variables.tf
touch terraform.tfvars outputs.tf .gitignore
```

### Step 3: Configure AWS Provider

**File: providers.tf**

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}
```

### Step 4: Declare Input Variables

**File: variables.tf**

```hcl
variable "aws_region" {
  description = "AWS deployment region"
  type        = string
  default     = "ap-south-1"
}

variable "ami_id" {
  description = "Amazon Linux AMI ID"
  type        = string
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}

variable "instance_name" {
  description = "EC2 instance name"
  type        = string
  default     = "Day33-Terraform-EC2"
}

variable "environment" {
  description = "Deployment environment"
  type        = string
  default     = "Dev"
}
```

### Step 5: Assign Variable Values

**File: terraform.tfvars**

```hcl
aws_region    = "ap-south-1"
ami_id        = "YOUR_VALID_AMI_ID"
instance_type = "t3.micro"
instance_name = "Day33-Terraform-EC2"
environment   = "Dev"
```

Replace `YOUR_VALID_AMI_ID` with a valid Amazon Linux 2023 AMI ID from the AWS Mumbai region.

### Step 6: Create EC2 Resource

**File: main.tf**

```hcl
resource "aws_instance" "web_server" {
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = {
    Name        = var.instance_name
    Environment = var.environment
    Project     = "Day33-Terraform"
  }
}
```

### Step 7: Configure Outputs

**File: outputs.tf**

```hcl
output "instance_id" {
  description = "EC2 instance ID"
  value       = aws_instance.web_server.id
}

output "instance_private_ip" {
  description = "EC2 private IP address"
  value       = aws_instance.web_server.private_ip
}

output "instance_type" {
  description = "EC2 instance type"
  value       = aws_instance.web_server.instance_type
}
```

---

## 8. Terraform Lifecycle Commands

### Initialize Terraform

```bash
terraform init
```

Initializes the working directory and downloads provider plugins.

### Format Configuration

```bash
terraform fmt
```

Formats Terraform configuration files.

### Validate Configuration

```bash
terraform validate
```

Checks configuration syntax and internal consistency.

### Generate Execution Plan

```bash
terraform plan
```

Previews infrastructure changes before deployment.

### Apply Configuration

```bash
terraform apply
```

Creates or updates infrastructure after approval.

### Display Outputs

```bash
terraform output
```

Displays output values.

### List Managed Resources

```bash
terraform state list
```

Lists resources tracked in Terraform state.

### Inspect Resource State

```bash
terraform state show aws_instance.web_server
```

Displays the tracked resource attributes.

### Destroy Infrastructure

```bash
terraform destroy
```

Removes managed infrastructure after approval.

**Cost awareness:** Review the execution plan before applying changes. AWS resources may incur charges. Destroy only the resources created for this lab after completing the practical.

---

## 9. Terraform Variable Input Methods

### Default Value

```hcl
variable "instance_type" {
  default = "t3.micro"
}
```

### Variable File

```bash
terraform plan -var-file="dev.tfvars"
```

### Command-Line Variable

```bash
terraform plan -var="instance_type=t3.small"
```

### Environment Variable

```bash
export TF_VAR_instance_type="t3.micro"
```

### Variable Precedence

From highest to lowest priority:

1. Command-line `-var` and `-var-file` options
2. `*.auto.tfvars` files
3. `terraform.tfvars.json`
4. `terraform.tfvars`
5. Environment variables
6. Default values

---

## 10. Resource Dependencies

Terraform automatically identifies dependencies through resource references.

### Example

```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "app" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
}
```

Terraform creates the VPC before creating the subnet.

### Dependency Flow

```text
AWS VPC
   |
   v
AWS Subnet
```

This is called an implicit dependency.

Terraform also supports explicit dependencies using `depends_on`.

---

## 11. Terraform State File

Terraform maintains infrastructure information in a state file.

### State File

```text
terraform.tfstate
```

### State File Contains

- Resource IDs
- Resource attributes
- Resource mappings
- Managed infrastructure information

### Useful Commands

```bash
terraform state list
terraform state show aws_instance.web_server
```

### Important Practices

- Do not manually edit the state file.
- Do not commit state files to public repositories.
- Protect sensitive infrastructure information.
- Use secure remote state storage in team environments.

---

## 12. Git Ignore Configuration

**File: .gitignore**

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
terraform.tfvars
*.auto.tfvars
```

The `.terraform.lock.hcl` file should generally be committed to maintain consistent provider selections.

---

## 13. Real-World DevOps Use Case

A company may require separate infrastructure for multiple environments.

| Environment | Instance Type |
|-------------|---------------|
| Development | t3.micro |
| Testing | t3.small |
| Production | t3.medium |

Instead of maintaining separate resource configurations, we can use environment-specific variable files.

```bash
terraform plan -var-file="dev.tfvars"
terraform plan -var-file="test.tfvars"
terraform plan -var-file="prod.tfvars"
```

Each environment should have appropriately isolated state and access controls.

---

## 14. Common Errors and Solutions

### Error 1: Missing Required Variable

**Reason:** A required variable has no assigned value.

**Solution:** Provide the value through `terraform.tfvars` or `-var`.

### Error 2: Undeclared Input Variable

**Reason:** The variable is missing or incorrectly referenced.

**Solution:** Verify the variable declaration and name.

### Error 3: Provider Not Initialized

**Solution:**

```bash
terraform init
```

### Error 4: Invalid AMI ID

**Reason:** The AMI is unavailable in the selected AWS region.

**Solution:** Verify the AMI ID and AWS region.

### Error 5: AWS Authentication Failure

**Solution:**

```bash
aws sts get-caller-identity
```

Verify that valid AWS credentials are available.

---

## 15. Interview Questions and Answers

### Q1. What is a Terraform provider?

A provider is a plugin that allows Terraform to communicate with external platforms like AWS, Azure, GCP and VMware.

### Q2. What is a Terraform resource?

A resource is an infrastructure component managed by Terraform, such as an EC2 instance, VPC or S3 bucket.

### Q3. Why do we use variables?

Variables help avoid hardcoding and make Terraform configurations reusable across environments.

### Q4. What is the difference between variables.tf and terraform.tfvars?

`variables.tf` declares input variables, while `terraform.tfvars` provides their values.

### Q5. How do we reference a variable?

Using the `var` keyword.

```hcl
var.instance_type
```

### Q6. What is the difference between plan and apply?

`terraform plan` previews infrastructure changes, while `terraform apply` executes them.

### Q7. What is Terraform state?

Terraform state tracks the mapping between configuration resources and real infrastructure.

### Q8. What are Terraform outputs?

Outputs expose useful resource information, such as instance IDs and IP addresses.

---

## 16. Day 33 Practical Assignment Checklist

- [ ] Verify Terraform installation.
- [ ] Verify AWS CLI authentication.
- [ ] Create project directory.
- [ ] Create providers.tf.
- [ ] Configure AWS provider.
- [ ] Configure provider version constraint.
- [ ] Create variables.tf.
- [ ] Declare string variables.
- [ ] Declare number variable.
- [ ] Declare boolean variable.
- [ ] Declare list variable.
- [ ] Declare map variable.
- [ ] Create terraform.tfvars.
- [ ] Provide AWS region variable.
- [ ] Provide valid AMI ID.
- [ ] Provide instance type.
- [ ] Create main.tf.
- [ ] Define EC2 resource.
- [ ] Reference input variables.
- [ ] Configure resource tags.
- [ ] Create outputs.tf.
- [ ] Define instance ID output.
- [ ] Define private IP output.
- [ ] Run terraform init.
- [ ] Run terraform fmt.
- [ ] Run terraform validate.
- [ ] Run terraform plan.
- [ ] Run terraform apply.
- [ ] Verify EC2 in AWS Console.
- [ ] Run terraform output.
- [ ] Inspect Terraform state.
- [ ] Modify a variable value.
- [ ] Review the updated plan.
- [ ] Apply the variable change.
- [ ] Destroy lab resources.

---

## 17. Key Learning Takeaways

- Providers connect Terraform with external platforms.
- Resources define infrastructure components.
- Variables make configurations reusable.
- Variable files simplify environment management.
- Outputs provide useful infrastructure information.
- Terraform state tracks managed resources.
- Terraform lifecycle commands automate infrastructure provisioning.

---

## 18. Conclusion

Day 33 focuses on the fundamental building blocks of Terraform: providers, resources and variables.

By combining these concepts, we can create reusable, maintainable and scalable Infrastructure as Code configurations.

---

## 19. Learning Progress

| Activity | Status |
|----------|--------|
| Theory | Covered |
| Practical Assignment | In Progress |
| Knowledge Test | Pending |
| Day 33 Completion | In Progress |

**Official Challenge Progress:** 32/77 days (41.6%)

---

## Tags

`DevOps` `Terraform` `AWS` `Infrastructure-as-Code` `IaC`
`Cloud-Computing` `EC2` `Automation` `Linux` `Day33`
`DevOps-Challenge` `Cloud-Engineering`
