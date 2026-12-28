# Day 34 – Terraform State, Outputs and Lifecycle

## 77-Day DevOps Challenge

**Day:** 34/77  
**Topic:** Terraform State, Outputs and Lifecycle  
**Category:** Infrastructure as Code (IaC)  
**Cloud Platform:** AWS  
**Tool:** Terraform  
**Learning Approach:** Theory + Hands-on Practical Implementation

---

## 1. Learning Objectives

The objective of Day 34 is to understand how Terraform tracks infrastructure, manages resource information and controls the lifecycle of infrastructure resources.

By the end of this session, I learned how to:

- Understand Terraform State and its importance.
- Work with local and remote state.
- Understand Terraform state locking.
- Identify infrastructure drift.
- Execute Terraform state management commands.
- Create and use Terraform output values.
- Protect sensitive output information.
- Understand Terraform lifecycle meta-arguments.
- Implement lifecycle rules in Terraform configurations.
- Manage AWS infrastructure using Terraform.

---

## 2. What is Terraform State?

Terraform State is a file that maintains information about the infrastructure managed by Terraform.

By default, Terraform stores this information in a file named:

```text
terraform.tfstate
```

Terraform uses this file to maintain the relationship between the resources defined in Terraform configuration files and the actual infrastructure deployed in the cloud.

### Why is Terraform State Important?

Terraform State helps Terraform:

1. Track created infrastructure resources.
2. Identify existing resources.
3. Compare the configuration with the current infrastructure.
4. Determine which resources need to be created, updated or destroyed.
5. Maintain resource dependencies.
6. Store resource attributes and identifiers.

### Example

Suppose we create an EC2 instance using Terraform.

```hcl
resource "aws_instance" "web_server" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t2.micro"

  tags = {
    Name = "Terraform-Web-Server"
  }
}
```

After executing:

```bash
terraform init
terraform plan
terraform apply
```

Terraform records information about the created EC2 instance in its state.

The state helps Terraform identify that `aws_instance.web_server` represents an existing AWS EC2 instance.

**Important:** Terraform State can contain sensitive information. Never commit state files containing sensitive data to a public GitHub repository.

---

## 3. Local State vs Remote State

Terraform supports different state storage approaches.

### A. Local State

Local state is the default storage method.

Terraform stores the state file in the working directory.

```text
terraform-project/
├── main.tf
├── variables.tf
├── outputs.tf
└── terraform.tfstate
```

**Advantages:**

- Simple to configure.
- No additional backend infrastructure required.
- Suitable for learning and individual testing.

**Disadvantages:**

- Difficult to share with a team.
- Risk of losing the state file.
- Requires careful backup and access management.
- Not suitable for shared production workflows.

### B. Remote State

Remote State stores Terraform State in an external storage system.

For example:

- AWS S3
- Azure Blob Storage
- Google Cloud Storage
- Terraform Cloud

**Advantages:**

- Shared state access for teams.
- Centralized state management.
- Better backup and access-control options.
- Supports collaborative infrastructure management.

### Local vs Remote State Comparison

| Feature | Local State | Remote State |
|---|---|---|
| Storage | Local machine | Remote backend |
| Team collaboration | Limited | Supported |
| Centralized storage | No | Yes |
| Backup | Manual or local | Depends on backend configuration |
| Production suitability | Limited | Commonly preferred |

---

## 4. Terraform Remote State Using AWS S3

AWS S3 can be used to store Terraform State remotely.

### Architecture

```text
Developer / Administrator
          |
          v
     Terraform CLI
          |
          v
    AWS S3 Backend
          |
          v
   terraform.tfstate
```

### Step 1: Create an S3 Bucket

Create a dedicated S3 bucket for Terraform State.

Example bucket name:

```text
my-terraform-state-bucket-2026
```

The bucket name must be globally unique.

Recommended configuration:

- Enable S3 Versioning.
- Enable appropriate encryption.
- Restrict bucket access.
- Apply least-privilege IAM permissions.
- Enable public access blocking.

### Step 2: Configure the S3 Backend

Create a backend configuration in your Terraform configuration:

```hcl
terraform {
  backend "s3" {
    bucket       = "my-terraform-state-bucket-2026"
    key          = "dev/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

**Explanation:**

- `bucket`: S3 bucket used to store the state.
- `key`: Location of the state file inside the bucket.
- `region`: AWS region where the bucket exists.
- `encrypt`: Enables encryption for the state object.
- `use_lockfile`: Uses an S3 lock file to coordinate state access.

### Step 3: Initialize Terraform

```bash
terraform init
```

If you are migrating an existing local state to the S3 backend, Terraform can prompt you to migrate the state.

Use:

```bash
terraform init -migrate-state
```

Review the migration carefully before confirming.

### Important Note

The S3 backend supports native state locking through `use_lockfile = true` in current Terraform versions.

The older DynamoDB-based locking approach is deprecated. Do not assume that a DynamoDB table is required for new S3 backend configurations.

---

## 5. What is Terraform State Locking?

State locking prevents multiple Terraform operations from modifying the same state simultaneously.

### Why is State Locking Required?

Imagine two administrators working on the same infrastructure.

- Administrator A runs `terraform apply`.
- Administrator B also runs `terraform apply` at the same time.

Without proper coordination, simultaneous state operations can cause conflicts.

State locking helps prevent these conflicting operations.

### Example

```text
Administrator A
       |
       v
terraform apply
       |
       v
State Lock Acquired
       |
       v
Infrastructure Updated
       |
       v
State Lock Released

Administrator B
       |
       v
Waits until the state is available
```

**Key Points:**

- State locking is supported by compatible backends.
- S3 native locking uses a lock file.
- Do not manually delete an active lock file.
- Avoid force-unlocking unless you have verified that the lock belongs to an abandoned operation.

---

## 6. Understanding Infrastructure Drift

Infrastructure Drift occurs when actual infrastructure changes outside Terraform.

### Example

Terraform configuration:

```hcl
resource "aws_instance" "web_server" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t2.micro"
}
```

Suppose an administrator manually changes the EC2 instance type through the AWS Console.

The actual infrastructure no longer matches the Terraform configuration.

This difference is called infrastructure drift.

### How to Detect Drift

Run:

```bash
terraform plan -refresh-only
```

This command checks and plans updates to the state based on the actual infrastructure.

To apply the refreshed state:

```bash
terraform apply -refresh-only
```

To review the normal desired configuration changes:

```bash
terraform plan
```

**Important:** `terraform plan -refresh-only` is a review operation. It does not automatically update the state file unless you apply the refresh-only plan.

### Why Drift Detection Matters

- Maintains infrastructure consistency.
- Identifies manual configuration changes.
- Helps prevent unexpected deployments.
- Improves infrastructure governance.
- Supports reliable production operations.

---

## 7. Terraform State Management Commands

Terraform provides commands to inspect and manage state.

### 1. List Resources

```bash
terraform state list
```

Lists all resources currently tracked in Terraform State.

### 2. Show Resource Details

```bash
terraform state show aws_instance.web_server
```

Displays detailed information about a particular resource.

### 3. Move a Resource

```bash
terraform state mv aws_instance.web_server aws_instance.production_server
```

Changes the resource address recorded in the state.

Use this carefully and ensure that the Terraform configuration matches the new address.

### 4. Remove a Resource from State

```bash
terraform state rm aws_instance.web_server
```

Removes the resource from Terraform State without destroying the actual AWS resource.

**Important:** If the resource remains in the configuration, Terraform may plan to create another resource during a future apply.

### 5. Pull State

```bash
terraform state pull
```

Retrieves the current state snapshot from the configured backend and prints it.

Handle the output securely because it may contain sensitive values.

### 6. Show Terraform Outputs

```bash
terraform output
```

Displays the root module's output values.

---

## 8. What are Terraform Outputs?

Terraform Outputs allow us to display useful information about deployed infrastructure.

For example:

- EC2 instance ID.
- Public IP address.
- Private IP address.
- Load balancer DNS name.
- S3 bucket name.
- Resource identifiers.

### Example: outputs.tf

```hcl
output "instance_id" {
  description = "ID of the EC2 instance"
  value       = aws_instance.web_server.id
}

output "public_ip" {
  description = "Public IP address of the EC2 instance"
  value       = aws_instance.web_server.public_ip
}

output "instance_type" {
  description = "EC2 instance type"
  value       = aws_instance.web_server.instance_type
}
```

### Execute Terraform

```bash
terraform init
terraform plan
terraform apply
```

After successful deployment:

```bash
terraform output
```

To retrieve one specific output:

```bash
terraform output public_ip
```

To display an output in JSON format:

```bash
terraform output -json
```

### Why are Outputs Useful?

- Display important infrastructure details.
- Share information between Terraform modules.
- Support automation and deployment scripts.
- Help administrators retrieve resource information.
- Reduce the need to manually search the cloud console.

---

## 9. Sensitive Outputs in Terraform

Some output values contain confidential information.

Examples:

- Passwords.
- Database credentials.
- Private keys.
- Access tokens.

Terraform supports the `sensitive` argument.

### Example

```hcl
output "database_password" {
  description = "Database password"
  value       = var.database_password
  sensitive   = true
}
```

Terraform masks sensitive output values in normal CLI output.

**Important Security Considerations:**

- Sensitive values may still be stored in Terraform State.
- The `sensitive` argument does not encrypt or remove values from state.
- Never commit secrets or state files to GitHub.
- Use appropriate backend encryption and access controls.
- Prefer secure secret-management systems for credentials.

---

## 10. What is Terraform Resource Lifecycle?

Terraform Lifecycle controls how Terraform handles resource creation, modification and destruction.

Terraform provides lifecycle meta-arguments inside resource blocks.

The main lifecycle meta-arguments covered today are:

1. `create_before_destroy`
2. `prevent_destroy`
3. `ignore_changes`
4. `replace_triggered_by`

---

## 11. create_before_destroy

By default, Terraform may destroy an existing resource before creating its replacement when a change requires replacement.

The `create_before_destroy` argument changes this behavior.

### Example

```hcl
resource "aws_instance" "web_server" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t2.micro"

  lifecycle {
    create_before_destroy = true
  }
}
```

### Explanation

When a change requires the EC2 instance to be replaced:

**Default behavior:**

```text
Destroy Existing Instance
          |
          v
Create New Instance
```

**With create_before_destroy:**

```text
Create New Instance
          |
          v
Destroy Old Instance
```

### Benefits

- Helps reduce downtime.
- Useful for replacement scenarios.
- Supports safer infrastructure updates.

**Important:** The cloud provider must allow both old and new resources to exist simultaneously. Name conflicts, fixed IP addresses and resource quotas can prevent this approach from working.

---

## 12. prevent_destroy

The `prevent_destroy` lifecycle rule protects a resource from being destroyed through Terraform while the rule remains in its configuration.

### Example

```hcl
resource "aws_db_instance" "production_db" {
  allocated_storage = 20
  engine            = "mysql"
  instance_class    = "db.t3.micro"

  lifecycle {
    prevent_destroy = true
  }
}
```

### Explanation

If Terraform plans to destroy this resource while `prevent_destroy` is active, Terraform rejects the operation.

### Where is it Useful?

- Production databases.
- Critical infrastructure.
- Important storage resources.
- Business-critical resources.

**Important:** This is not a complete backup or deletion-protection system. Removing the resource block also removes the lifecycle rule from the configuration. Use provider-level deletion protection and backups where appropriate.

---

## 13. ignore_changes

The `ignore_changes` argument tells Terraform to ignore changes to selected resource attributes during update planning.

### Example

```hcl
resource "aws_instance" "web_server" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t2.micro"

  tags = {
    Name = "Web-Server"
  }

  lifecycle {
    ignore_changes = [
      tags
    ]
  }
}
```

### Explanation

Suppose an administrator manually adds or modifies tags through the AWS Console.

Terraform normally detects the difference between the configuration and actual infrastructure.

With `ignore_changes`, Terraform ignores changes to the specified tags when planning updates.

### Benefits

- Useful when certain attributes are managed externally.
- Reduces unnecessary configuration updates.
- Supports shared management of selected resource attributes.

**Important:** Use `ignore_changes` carefully. Ignoring too many attributes can hide configuration drift.

---

## 14. replace_triggered_by

The `replace_triggered_by` lifecycle argument causes a resource to be replaced when a referenced resource or resource attribute changes.

### Example

```hcl
resource "aws_instance" "web_server" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t2.micro"
}

resource "aws_instance" "application_server" {
  ami           = "ami-yyyyyyyy"
  instance_type = "t2.micro"

  lifecycle {
    replace_triggered_by = [
      aws_instance.web_server.id
    ]
  }
}
```

### Explanation

If the referenced `web_server` instance is replaced and its ID changes, Terraform plans to replace the `application_server` instance as well.

### Benefits

- Coordinates related resource replacements.
- Helps maintain infrastructure dependencies.
- Provides more control over replacement behavior.

**Important:** The referenced resource or attribute must be suitable for use as a replacement trigger. Review the Terraform plan before applying.

---

## 15. Practical AWS Terraform Example

### Project Structure

```text
day-34-terraform/
│
├── provider.tf
├── main.tf
├── variables.tf
├── outputs.tf
└── terraform.tfvars
```

### provider.tf

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }

  required_version = ">= 1.11.0"
}

provider "aws" {
  region = var.aws_region
}
```

### variables.tf

```hcl
variable "aws_region" {
  description = "AWS region"
  type        = string
  default     = "ap-south-1"
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t3.micro"
}

variable "ami_id" {
  description = "Valid Amazon Linux AMI ID for the selected region"
  type        = string
}
```

### terraform.tfvars

```hcl
ami_id = "ami-xxxxxxxx"
```

Replace the example AMI ID with a valid Amazon Linux AMI ID for your selected AWS region.

### main.tf

```hcl
resource "aws_instance" "web_server" {
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = {
    Name        = "Day34-Terraform-Server"
    Environment = "Learning"
  }

  lifecycle {
    create_before_destroy = true
  }
}
```

### outputs.tf

```hcl
output "instance_id" {
  description = "EC2 instance ID"
  value       = aws_instance.web_server.id
}

output "public_ip" {
  description = "EC2 public IP"
  value       = aws_instance.web_server.public_ip
}

output "private_ip" {
  description = "EC2 private IP"
  value       = aws_instance.web_server.private_ip
}
```

### Execute the Configuration

**Step 1: Initialize Terraform**

```bash
terraform init
```

**Step 2: Validate Configuration**

```bash
terraform validate
```

**Step 3: Format Configuration**

```bash
terraform fmt
```

**Step 4: Generate Execution Plan**

```bash
terraform plan
```

**Step 5: Deploy Infrastructure**

```bash
terraform apply
```

**Step 6: Display Outputs**

```bash
terraform output
```

**Step 7: Inspect State**

```bash
terraform state list
```

**Step 8: Inspect EC2 Resource**

```bash
terraform state show aws_instance.web_server
```

**Step 9: Clean Up Infrastructure**

```bash
terraform destroy
```

Review the destruction plan and confirm only when you are sure the resources are safe to remove.

---

## 16. Important Terraform Commands – Quick Reference

| Command | Purpose |
|---|---|
| `terraform init` | Initialize working directory |
| `terraform validate` | Validate configuration |
| `terraform fmt` | Format configuration |
| `terraform plan` | Preview infrastructure changes |
| `terraform apply` | Apply infrastructure changes |
| `terraform destroy` | Destroy managed infrastructure |
| `terraform output` | Display output values |
| `terraform state list` | List tracked resources |
| `terraform state show` | Show resource details |
| `terraform state mv` | Move resource address |
| `terraform state rm` | Remove resource from state |
| `terraform state pull` | Retrieve state snapshot |
| `terraform plan -refresh-only` | Review infrastructure drift |
| `terraform apply -refresh-only` | Update state from actual infrastructure |

---

## 17. Best Practices

1. Use remote state for team-based infrastructure management.
2. Enable S3 bucket versioning for state recovery.
3. Enable encryption and restrict access to state files.
4. Use native state locking where supported.
5. Never manually edit Terraform State unless absolutely necessary.
6. Never commit `terraform.tfstate` or state backups to GitHub.
7. Add sensitive files to `.gitignore`.
8. Use meaningful output names and descriptions.
9. Mark sensitive outputs appropriately.
10. Use lifecycle rules only when there is a clear operational requirement.
11. Always review `terraform plan` before applying changes.
12. Use separate state and infrastructure environments for development, testing and production.
13. Keep Terraform and provider versions controlled.
14. Back up important state and maintain a recovery process.

### Recommended .gitignore

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
*.tfvars
*.tfvars.json
crash.log
```

Commit a sanitized example variable file such as `terraform.tfvars.example` when useful. Do not commit actual credentials or secrets.

---

## 18. Knowledge Check – Important Interview Questions

**Q1. What is Terraform State?**

Terraform State is a file or stored snapshot that tracks infrastructure resources managed by Terraform.

**Q2. What is the default Terraform State file name?**

`terraform.tfstate`

**Q3. What is the difference between local and remote state?**

Local state is stored on the local machine, whereas remote state is stored in an external backend such as AWS S3.

**Q4. Why is state locking important?**

It prevents conflicting Terraform operations from modifying the same state simultaneously.

**Q5. What is infrastructure drift?**

Infrastructure drift occurs when actual infrastructure changes outside Terraform and no longer matches the expected configuration.

**Q6. Which command lists resources in Terraform State?**

```bash
terraform state list
```

**Q7. What is the purpose of Terraform Outputs?**

Outputs display useful information about deployed infrastructure, such as resource IDs and IP addresses.

**Q8. Does sensitive=true encrypt a Terraform output in the state file?**

No. It masks sensitive values in normal CLI output, but does not remove or encrypt them in the state.

**Q9. What does create_before_destroy do?**

It creates a replacement resource before destroying the existing resource when replacement is required.

**Q10. What is the purpose of prevent_destroy?**

It prevents Terraform from destroying a protected resource while the lifecycle rule is present in its configuration.

**Q11. What does ignore_changes do?**

It tells Terraform to ignore changes to specified resource attributes during update planning.

**Q12. What does replace_triggered_by do?**

It triggers replacement of a resource when a referenced resource or attribute changes.

---

## 19. Day 34 Learning Summary

Today I learned how Terraform manages infrastructure beyond initial provisioning.

The most important concepts covered were:

- Terraform State and resource tracking.
- Local and remote state management.
- AWS S3 backend configuration.
- State locking and collaboration.
- Infrastructure drift detection.
- Terraform state management commands.
- Output values and sensitive outputs.
- Resource lifecycle management.
- Lifecycle meta-arguments.
- Practical AWS EC2 provisioning and cleanup.

**Key Takeaway:**

Terraform is not just an infrastructure provisioning tool. Effective Terraform usage also requires understanding state management, infrastructure drift, resource outputs and lifecycle control.

---

## 20. Progress Tracker – 77-Day DevOps Challenge

| Day | Topic | Status |
|---|---|---|
| Day 33 | Terraform Providers, Resources and Variables | Completed |
| Day 34 | Terraform State, Outputs and Lifecycle | Practical completed; test pending |
| Day 35 | Next scheduled topic | Upcoming |

**Official Progress:** 33/77 Days Completed (42.9%)

**Day 34 Practical Checklist:** 35/35 completed.

**Day 34 Knowledge Test:** Pending.

---

## Conclusion

Day 34 strengthened my understanding of Terraform state management and resource lifecycle operations.

These concepts are important for managing cloud infrastructure safely, especially when working with shared environments and production resources.

Continuing the journey with hands-on implementation and practical learning.

#77DaysOfDevOps #DevOps #Terraform #InfrastructureAsCode #IaC #AWS #CloudComputing #TerraformState #TerraformLifecycle #Automation #LearningByDoing
