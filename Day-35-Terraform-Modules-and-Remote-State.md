# Day 35 – Terraform Modules and Remote State

## 77-Day DevOps Challenge

### Overview

On Day 35 of my 77-Day DevOps Challenge, I learned about Terraform Modules and Remote State Management.

In real-world DevOps environments, infrastructure configurations can become large and complex. Writing the same Terraform configuration repeatedly increases duplication and makes infrastructure difficult to maintain.

Terraform Modules help us create reusable infrastructure components, while Remote State allows multiple team members to manage infrastructure using a centralized state file.

---

## Learning Objectives

- Understand Terraform Modules.
- Understand Root and Child Modules.
- Create reusable infrastructure modules.
- Use module input variables and outputs.
- Deploy AWS EC2 instances using modules.
- Understand Terraform State Management.
- Configure an AWS S3 Remote Backend.
- Understand State Locking.
- Migrate Local State to Remote State.
- Manage multiple environments.
- Understand Remote State Data Sources.
- Follow Terraform best practices.

---

## 1. What is a Terraform Module?

A Terraform Module is a collection of Terraform configuration files that are used together to manage infrastructure.

Modules allow us to organize infrastructure into reusable components.

For example, instead of writing EC2 configuration repeatedly, we can create one EC2 module and reuse it whenever required.

### Without Modules

- Repeated infrastructure configuration.
- Difficult maintenance.
- More chances of configuration errors.
- Poor scalability.
- Difficult infrastructure standardization.

### With Modules

- Reusable infrastructure code.
- Easy maintenance.
- Consistent configurations.
- Better scalability.
- Reduced code duplication.
- Improved collaboration.

---

## 2. Types of Terraform Modules

### Root Module

The Root Module is the main working directory where Terraform commands are executed.

Every Terraform configuration has a Root Module.

### Child Module

A Child Module is a reusable module called by the Root Module or another module.

### Public Module

A publicly available module that can be downloaded from the Terraform Registry.

### Local Module

A module stored locally within the project directory.

---

## 3. Terraform Module Architecture

```text
terraform-project/
│
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
├── providers.tf
├── backend.tf
│
└── modules/
    │
    └── ec2/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

### File Responsibilities

| File | Purpose |
|---|---|
| main.tf | Calls the Child Module |
| variables.tf | Defines input variables |
| outputs.tf | Displays output values |
| terraform.tfvars | Stores variable values |
| providers.tf | Configures the AWS provider |
| backend.tf | Configures Remote State |
| modules/ec2/main.tf | Creates EC2 infrastructure |
| modules/ec2/variables.tf | Defines module inputs |
| modules/ec2/outputs.tf | Returns module outputs |

---

## 4. Practical Lab – Creating an EC2 Module

### Step 1: Create Project Directory

```bash
mkdir -p terraform-day35/modules/ec2
cd terraform-day35
```

### Step 2: Configure AWS Provider

File: `providers.tf`

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "ap-south-1"
}
```

The AWS provider allows Terraform to communicate with AWS services.

---

## 5. Create Child Module

### EC2 Resource Configuration

File: `modules/ec2/main.tf`

```hcl
resource "aws_instance" "this" {
  ami           = var.ami_id
  instance_type = var.instance_type

  tags = {
    Name = var.instance_name
  }
}
```

This configuration creates an EC2 instance using values received from the Root Module.

### Module Input Variables

File: `modules/ec2/variables.tf`

```hcl
variable "ami_id" {
  description = "AMI ID for EC2"
  type        = string
}

variable "instance_type" {
  description = "EC2 instance type"
  type        = string
  default     = "t2.micro"
}

variable "instance_name" {
  description = "EC2 instance name"
  type        = string
}
```

### Module Outputs

File: `modules/ec2/outputs.tf`

```hcl
output "instance_id" {
  value = aws_instance.this.id
}

output "private_ip" {
  value = aws_instance.this.private_ip
}

output "public_ip" {
  value = aws_instance.this.public_ip
}
```

Outputs allow the Child Module to return useful information to the Root Module.

---

## 6. Call the Child Module

File: `main.tf`

```hcl
module "ec2" {
  source = "./modules/ec2"

  ami_id        = var.ami_id
  instance_type = var.instance_type
  instance_name = var.instance_name
}
```

### Understanding the Configuration

- `module` – Declares a module block.
- `ec2` – Local name of the module.
- `source` – Location of the module.
- `ami_id` – AMI passed to the module.
- `instance_type` – EC2 instance type.
- `instance_name` – Name assigned to the EC2 instance.

---

## 7. Root Module Variables

File: `variables.tf`

```hcl
variable "ami_id" {
  type = string
}

variable "instance_type" {
  type    = string
  default = "t2.micro"
}

variable "instance_name" {
  type    = string
  default = "Day35-EC2"
}
```

File: `terraform.tfvars`

```hcl
ami_id        = "ami-REPLACE_WITH_VALID_AMI"
instance_type = "t2.micro"
instance_name = "Day35-EC2"
```

Use a valid AMI ID available in the selected AWS region.

---

## 8. Access Module Outputs

File: `outputs.tf`

```hcl
output "ec2_instance_id" {
  value = module.ec2.instance_id
}

output "ec2_private_ip" {
  value = module.ec2.private_ip
}

output "ec2_public_ip" {
  value = module.ec2.public_ip
}
```

### Module Output Syntax

```hcl
module.<module_name>.<output_name>
```

Example:

```hcl
module.ec2.instance_id
```

This allows us to access Child Module outputs from the Root Module.

---

## 9. Terraform Deployment Commands

### Check Terraform Version

```bash
terraform version
```

### Initialize Terraform

```bash
terraform init
```

Initializes the working directory and downloads required providers and modules.

### Format Configuration

```bash
terraform fmt -recursive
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

Displays the proposed infrastructure changes.

### Deploy Infrastructure

```bash
terraform apply
```

Creates infrastructure after approval.

### Display Outputs

```bash
terraform output
```

Displays output values.

### List Managed Resources

```bash
terraform state list
```

Displays resources tracked in the Terraform State.

### Inspect a Resource

```bash
terraform state show module.ec2.aws_instance.this
```

Displays the state information for the EC2 instance.

---

## 10. Reusing Modules with for_each

One of the main advantages of Terraform Modules is infrastructure reusability.

We can create multiple EC2 instances using the same module.

Example:

```hcl
locals {
  instances = {
    web = "Web-Server"
    app = "Application-Server"
  }
}

module "ec2" {
  source   = "./modules/ec2"
  for_each = local.instances

  ami_id        = var.ami_id
  instance_type = var.instance_type
  instance_name = each.value
}
```

### Benefits

- Deploy multiple instances.
- Reduce duplicate code.
- Maintain consistent configurations.
- Easily add or remove infrastructure.

Access an individual module output:

```hcl
module.ec2["web"].instance_id
```

---

# Terraform Remote State Management

## 11. What is Terraform State?

Terraform State is a file that stores information about infrastructure managed by Terraform.

By default, Terraform stores state locally in:

```text
terraform.tfstate
```

Terraform uses state to maintain a mapping between configuration and real infrastructure.

### State Contains

- Resource IDs.
- Resource attributes.
- Infrastructure metadata.
- Resource dependencies.
- Provider information.
- Current recorded infrastructure state.

### Why State is Important

Terraform uses state to determine which resources need to be:

- Created.
- Updated.
- Replaced.
- Destroyed.

---

## 12. Limitations of Local State

Local State works well for individual learning and small projects.

However, it has limitations in team environments.

- State file exists on one machine.
- Difficult team collaboration.
- Risk of state file loss.
- No centralized state management.
- Possibility of conflicting changes.
- Sensitive information may be exposed.
- Difficult integration with CI/CD pipelines.

---

## 13. What is Remote State?

Remote State stores the Terraform State file in a centralized remote backend instead of the local machine.

For this lab, I used AWS S3 as the Remote State backend.

### Remote State Architecture

```text
Developer 1 ──┐
              │
Developer 2 ──┼── Terraform ── AWS S3 Backend
              │                    │
CI/CD Pipeline┘              State File
                                   │
                              State Locking
```

### Benefits of Remote State

- Centralized state storage.
- Better team collaboration.
- State locking.
- State file versioning.
- Improved recovery options.
- Integration with CI/CD pipelines.
- Access control using AWS IAM.
- Encryption of state data.

---

## 14. Configure AWS S3 Remote Backend

### Step 1: Create an S3 Bucket

Create a dedicated S3 bucket for Terraform State.

Example bucket name:

```text
devops-terraform-state-day35
```

The bucket name must be globally unique.

### Recommended Bucket Settings

- Enable Bucket Versioning.
- Enable Server-Side Encryption.
- Block Public Access.
- Configure restricted IAM permissions.
- Avoid storing credentials in Terraform files.

### AWS CLI Command

```bash
aws s3api create-bucket \
  --bucket devops-terraform-state-day35 \
  --region ap-south-1 \
  --create-bucket-configuration LocationConstraint=ap-south-1
```

### Enable Versioning

```bash
aws s3api put-bucket-versioning \
  --bucket devops-terraform-state-day35 \
  --versioning-configuration Status=Enabled
```

---

## 15. Configure S3 Backend

File: `backend.tf`

```hcl
terraform {
  backend "s3" {
    bucket       = "devops-terraform-state-day35"
    key          = "day35/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

The `use_lockfile` setting enables native S3 state locking in supported Terraform versions (1.10 and later).

### Backend Parameters

| Parameter | Description |
|---|---|
| bucket | S3 bucket name |
| key | State file path inside S3 |
| region | AWS region |
| encrypt | Enables state encryption |
| use_lockfile | Enables native S3 state locking |

The backend bucket must already exist before initializing the S3 backend.

---

## 16. Migrate Local State to Remote State

If infrastructure already exists with Local State, we can migrate the state to S3.

### Step 1: Verify Existing State

```bash
terraform state list
```

### Step 2: Back Up Local State

```bash
cp terraform.tfstate terraform.tfstate.backup
```

### Step 3: Add Backend Configuration

Create the `backend.tf` file with the S3 backend configuration.

### Step 4: Initialize Backend Migration

```bash
terraform init -migrate-state
```

Terraform will ask for confirmation to copy the existing state to the new backend.

### Step 5: Verify Remote State

```bash
terraform state list
```

Check the S3 bucket for the state file.

```bash
aws s3 ls s3://devops-terraform-state-day35/day35/
```

### Step 6: Verify Infrastructure

```bash
terraform plan
```

If the configuration and infrastructure are synchronized, Terraform should report no changes.

---

## 17. What is Terraform State Locking?

State Locking prevents multiple Terraform operations from modifying the same state simultaneously.

### Example

Suppose two DevOps Engineers are working on the same infrastructure.

- Engineer A runs `terraform apply`.
- Engineer B runs `terraform apply` at the same time.
- Without locking, conflicting changes could damage the state.
- With locking, the second operation cannot acquire the state lock until it becomes available.

### State Locking Flow

```text
Engineer A
    |
Acquire State Lock
    |
Terraform Apply
    |
Update State
    |
Release State Lock
    |
Engineer B Can Proceed
```

### State Locking Benefits

- Prevents simultaneous state modifications.
- Reduces conflicting infrastructure changes.
- Protects state consistency.
- Improves team collaboration.

### Important Commands

```bash
terraform plan -lock-timeout=60s
```

```bash
terraform apply -lock-timeout=60s
```

Terraform also provides `terraform force-unlock`, but it should only be used after confirming that no active operation owns the lock.

---

## 18. Remote State Data Source

Terraform can read outputs from another Terraform State using the `terraform_remote_state` data source.

Example:

```hcl
data "terraform_remote_state" "network" {
  backend = "s3"

  config = {
    bucket = "devops-terraform-state-day35"
    key    = "network/terraform.tfstate"
    region = "ap-south-1"
  }
}
```

Access an output:

```hcl
data.terraform_remote_state.network.outputs.vpc_id
```

### Practical Use Case

A networking team creates:

- VPC.
- Subnets.
- Route Tables.
- Internet Gateway.

An application team can use the exported network outputs when deploying application infrastructure.

### Important Security Note

Access to remote state can also provide access to the underlying state snapshot. Permissions should be carefully restricted. Where possible, share required values through dedicated services such as AWS Systems Manager Parameter Store.

---

## 19. Environment Separation

In real-world projects, infrastructure is commonly divided into multiple environments.

- Development.
- Testing.
- Staging.
- Production.

### Recommended Directory Structure

```text
terraform-project/
│
├── modules/
│   └── ec2/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
│
└── environments/
    │
    ├── dev/
    │   ├── main.tf
    │   ├── variables.tf
    │   ├── backend.tf
    │   └── terraform.tfvars
    │
    ├── staging/
    │   ├── main.tf
    │   ├── variables.tf
    │   ├── backend.tf
    │   └── terraform.tfvars
    │
    └── prod/
        ├── main.tf
        ├── variables.tf
        ├── backend.tf
        └── terraform.tfvars
```

### Separate State Files

```text
dev/terraform.tfstate
staging/terraform.tfstate
prod/terraform.tfstate
```

### Advantages

- Environment isolation.
- Reduced risk of accidental changes.
- Separate infrastructure configurations.
- Reusable modules.
- Independent deployment processes.

---

## 20. Terraform Workspaces

Terraform Workspaces allow us to maintain separate state instances for the same configuration.

### List Workspaces

```bash
terraform workspace list
```

### Create Workspace

```bash
terraform workspace new dev
```

### Select Workspace

```bash
terraform workspace select dev
```

### Show Current Workspace

```bash
terraform workspace show
```

### Create Production Workspace

```bash
terraform workspace new prod
```

### Important Difference

Workspaces separate state, but they do not automatically provide separate credentials, permissions or configuration.

For production environments, separate configurations, backends and AWS accounts can provide stronger isolation.

---

## 21. Local State vs Remote State

| Feature | Local State | Remote State |
|---|---|---|
| Storage | Local machine | Remote backend |
| Collaboration | Limited | Better |
| State Locking | Local locking | Backend-dependent |
| Centralized Storage | No | Yes |
| Versioning | Manual | Supported by S3 |
| Recovery | Manual | Improved with versioning |
| CI/CD Integration | Difficult | Easier |
| Team Environment | Limited | Recommended |

---

## 22. Important Terraform Commands

| Command | Purpose |
|---|---|
| terraform init | Initialize project |
| terraform init -migrate-state | Migrate state |
| terraform init -reconfigure | Reconfigure backend |
| terraform fmt -recursive | Format configuration |
| terraform validate | Validate configuration |
| terraform plan | Preview changes |
| terraform apply | Deploy infrastructure |
| terraform output | Display outputs |
| terraform state list | List managed resources |
| terraform state show | Inspect resource state |
| terraform state pull | Retrieve state snapshot |
| terraform workspace list | List workspaces |
| terraform workspace show | Show active workspace |
| terraform destroy | Remove managed infrastructure |

---

## 23. Terraform Best Practices

- Use reusable modules.
- Follow consistent naming conventions.
- Use input variables and outputs.
- Use Remote State for team environments.
- Enable State Locking.
- Enable S3 Bucket Versioning.
- Enable encryption.
- Restrict backend access using IAM.
- Never commit AWS credentials.
- Never commit Terraform State files.
- Review the execution plan before applying changes.
- Maintain separate environments.
- Pin provider and module versions appropriately.
- Commit the provider dependency lock file.
- Clean up unused AWS resources.

---

## 24. GitHub .gitignore Configuration

File: `.gitignore`

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfplan
*.tfvars
*.tfvars.json
crash.log
crash.*.log
override.tf
override.tf.json
*_override.tf
*_override.tf.json
```

### Files to Commit

- main.tf
- variables.tf
- outputs.tf
- providers.tf
- backend.tf
- Module configuration files.
- .gitignore
- .terraform.lock.hcl
- README.md

### Files Not to Commit

- Terraform State files.
- AWS credentials.
- Sensitive variable files.
- Terraform execution plans.
- Downloaded provider binaries.
- Sensitive state backups.

Terraform State and plan files may contain sensitive information even when values are marked sensitive.

---

## 25. Real-World DevOps Use Cases

Terraform Modules and Remote State are widely useful for:

- AWS infrastructure automation.
- Multi-environment deployments.
- EC2 provisioning.
- VPC and networking automation.
- Infrastructure standardization.
- CI/CD pipeline integration.
- Infrastructure collaboration.
- Cloud resource management.
- Disaster recovery planning.
- Infrastructure change management.

---

## 26. Common Errors and Troubleshooting

### Error: Module Not Installed

**Reason:** Terraform has not initialized the module.

**Solution:**

```bash
terraform init
```

### Error: Unsupported Attribute

**Reason:** Incorrect module output name or missing output declaration.

**Solution:** Verify the Child Module's `outputs.tf` file.

### Error: Access Denied

**Reason:** Insufficient AWS permissions.

**Solution:** Verify AWS credentials and S3 backend permissions.

```bash
aws sts get-caller-identity
```

### Error: NoSuchBucket

**Reason:** The backend S3 bucket does not exist or the bucket name is incorrect.

**Solution:** Verify the bucket name and region.

### Error: Error Acquiring State Lock

**Reason:** Another Terraform operation may be using the same state.

**Solution:** Check the active operation and wait for the lock to be released.

### Error: Backend Configuration Changed

**Reason:** The backend configuration has been modified.

**Solution:**

```bash
terraform init -migrate-state
```

Use `-reconfigure` instead when intentionally configuring a backend without migrating the existing state.

---

## 27. Practical Assignment Checklist

- [ ] Create Terraform project directory.
- [ ] Configure AWS provider.
- [ ] Create modules directory.
- [ ] Create EC2 Child Module.
- [ ] Configure module resources.
- [ ] Define module input variables.
- [ ] Define module outputs.
- [ ] Configure Root Module.
- [ ] Create terraform.tfvars.
- [ ] Initialize Terraform.
- [ ] Format Terraform configuration.
- [ ] Validate configuration.
- [ ] Generate execution plan.
- [ ] Deploy EC2 using module.
- [ ] Verify EC2 in AWS Console.
- [ ] Verify Terraform outputs.
- [ ] Inspect Terraform State.
- [ ] Create S3 backend bucket.
- [ ] Enable S3 versioning.
- [ ] Enable encryption.
- [ ] Configure Remote State backend.
- [ ] Migrate Local State to S3.
- [ ] Verify Remote State file.
- [ ] Understand State Locking.
- [ ] Reuse module with for_each.
- [ ] Understand Remote State data source.
- [ ] Configure environment separation.
- [ ] Practice Terraform Workspaces.
- [ ] Configure .gitignore.
- [ ] Review Terraform best practices.
- [ ] Verify infrastructure using terraform plan.
- [ ] Review resources before cleanup.
- [ ] Destroy lab infrastructure.
- [ ] Verify AWS resource cleanup.
- [ ] Upload documentation to GitHub.

---

## 28. Infrastructure Cleanup

After completing the practical lab, remove unused AWS resources to avoid unnecessary charges.

### Destroy Managed Infrastructure

```bash
terraform plan -destroy
```

```bash
terraform destroy
```

### Verify State

```bash
terraform state list
```

### Verify AWS Resources

- EC2 instances.
- EBS volumes.
- Elastic IP addresses.
- S3 buckets.
- Other resources created during the lab.

Keep the backend available until all managed infrastructure has been destroyed or safely transferred.

Delete the dedicated lab backend only when its state is no longer required. Versioned S3 buckets may contain previous object versions.

---

## 29. Interview Questions

### Q1. What is a Terraform Module?

A Terraform Module is a collection of configuration files used to manage reusable infrastructure components.

### Q2. What is the difference between Root and Child Modules?

The Root Module is the main working directory, while a Child Module is called from another module to create reusable infrastructure.

### Q3. What is Terraform State?

Terraform State stores the mapping between Terraform configuration and managed infrastructure.

### Q4. Why do we use Remote State?

Remote State provides centralized storage, collaboration, state locking and better recovery options.

### Q5. How can we migrate Local State to S3?

Configure the S3 backend and execute:

```bash
terraform init -migrate-state
```

### Q6. What is State Locking?

State Locking prevents multiple Terraform operations from modifying the same state simultaneously.

### Q7. How do we access Child Module outputs?

```hcl
module.ec2.instance_id
```

### Q8. Can we reuse the same module multiple times?

Yes. We can use multiple module blocks, `count`, or `for_each` to reuse a module.

### Q9. Should we upload terraform.tfstate to GitHub?

No. Terraform State may contain sensitive infrastructure information and should be stored in a secure backend.

### Q10. What is the difference between Terraform Modules and Workspaces?

Modules provide reusable infrastructure code, while Workspaces provide separate state instances for the same configuration.

---

## 30. Key Takeaways

Today, I learned how to:

- Build reusable Terraform Modules.
- Manage Root and Child Modules.
- Pass input variables to modules.
- Retrieve module outputs.
- Deploy AWS EC2 infrastructure using modules.
- Configure S3 Remote State.
- Migrate Local State to Remote State.
- Understand State Locking.
- Use Remote State data sources.
- Separate infrastructure environments.
- Follow Terraform security and maintenance best practices.

---

## 31. Tools and Technologies Used

- Terraform
- AWS
- Amazon EC2
- Amazon S3
- AWS IAM
- AWS CLI
- HCL
- Linux
- Git
- GitHub
- Visual Studio Code

---

## 32. Challenge Progress

| Parameter | Status |
|---|---|
| Challenge | 77-Day DevOps Challenge |
| Current Day | Day 35 |
| Topic | Terraform Modules and Remote State |
| Practical Tasks | 35 |
| Knowledge Test | Pending |
| Official Completed Days | 34/77 |
| Overall Progress | 44.2% |

---

## 33. Conclusion

Day 35 of my 77-Day DevOps Challenge focused on Terraform Modules and Remote State Management.

I gained practical knowledge of creating reusable infrastructure modules, deploying AWS EC2 instances, configuring S3 as a remote backend, migrating Terraform State and understanding state locking.

These concepts are important for building scalable, maintainable and collaborative Infrastructure as Code solutions in real-world DevOps environments.

I will continue strengthening my Terraform and Cloud Automation skills through upcoming practical assignments.

---

## GitHub Repository

[MultiCloud-DevOps-AI-Challenge](https://github.com/atghode/MultiCloud-DevOps-AI-Challenge)

---

## Hashtags

#DevOps #Terraform #TerraformModules #RemoteState #InfrastructureAsCode #IaC #AWS #AmazonEC2 #AmazonS3 #StateLocking #CloudComputing #CloudAutomation #DevOpsEngineering #GitHub #77DaysDevOpsChallenge #LearningInPublic #CloudInfrastructure
