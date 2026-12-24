# Day 32 – Introduction to Terraform and Ansible

## 77-Day DevOps Challenge

## 1. Introduction

Today, I learned about Terraform and Ansible, two important tools in DevOps automation.

The primary objective of this session was to understand Infrastructure as Code (IaC), infrastructure provisioning, and configuration management.

---

## 2. Learning Objectives

- Understand Infrastructure as Code (IaC).
- Understand Terraform architecture and workflow.
- Learn Terraform providers and resources.
- Understand HCL syntax.
- Learn Terraform variables and outputs.
- Understand Terraform state files.
- Learn Ansible architecture.
- Understand inventory and playbooks.
- Execute Ansible ad-hoc commands.
- Understand Terraform and Ansible integration.

---

## 3. Infrastructure as Code (IaC)

Infrastructure as Code is a method of provisioning and managing infrastructure using configuration files instead of manual processes.

### Traditional Approach

- Login to the cloud console.
- Create virtual machines manually.
- Configure networking.
- Configure storage.
- Install required software.

### IaC Approach

- Write infrastructure configuration.
- Store configuration in Git.
- Execute automation tools.
- Provision infrastructure automatically.

### Advantages

- Reduces manual effort.
- Minimizes human errors.
- Improves consistency.
- Supports version control.
- Provides repeatable deployments.
- Improves infrastructure management.

---

# Part 1 – Terraform

## 4. What is Terraform?

Terraform is an Infrastructure as Code tool developed by HashiCorp.

It allows us to provision, update and destroy infrastructure using configuration files.

### Supported Platforms

- AWS
- Microsoft Azure
- Google Cloud Platform
- VMware

### Resources Managed by Terraform

- EC2 instances
- S3 buckets
- VPCs
- Subnets
- EBS volumes
- RDS databases
- Azure Virtual Machines
- GCP Compute Engine instances

---

## 5. Terraform Architecture

```text
Terraform Configuration (.tf)
           |
           v
      Terraform CLI
           |
           v
    Terraform Provider
           |
           v
       Cloud API
           |
           v
   Cloud Infrastructure
```

### Main Components

- Terraform CLI
- Providers
- Resources
- Variables
- Outputs
- State
- Modules

---

## 6. Terraform Project Structure

```text
terraform-project/
|
|-- main.tf
|-- providers.tf
|-- variables.tf
|-- outputs.tf
|-- terraform.tfvars
|-- terraform.tfstate
|-- .terraform/
|-- .terraform.lock.hcl
```

### File Descriptions

| File | Purpose |
|------|---------|
| main.tf | Infrastructure configuration |
| providers.tf | Provider configuration |
| variables.tf | Input variable definitions |
| outputs.tf | Output definitions |
| terraform.tfvars | Variable values |
| terraform.tfstate | Infrastructure state |
| .terraform/ | Downloaded providers and modules |
| .terraform.lock.hcl | Provider dependency lock file |

---

## 7. HashiCorp Configuration Language (HCL)

Terraform uses HCL for infrastructure configuration.

### Example

```hcl
resource "aws_instance" "web_server" {
  ami           = var.ami_id
  instance_type = "t2.micro"
}
```

### Explanation

- `resource` – Defines a managed resource.
- `aws_instance` – AWS EC2 resource type.
- `web_server` – Local resource name.
- `ami` – Operating system image ID.
- `instance_type` – EC2 instance size.

---

## 8. Terraform Provider

A provider is a plugin that allows Terraform to communicate with external platforms.

### AWS Provider Example

```hcl
provider "aws" {
  region = "ap-south-1"
}
```

### Azure Provider Example

```hcl
provider "azurerm" {
  features {}
}
```

### GCP Provider Example

```hcl
provider "google" {
  project = "my-project"
  region  = "asia-south1"
}
```

### Important Note

Never hardcode cloud credentials in Terraform configuration files.

---

## 9. Terraform Variables

Variables make Terraform configurations reusable and flexible.

### variables.tf

```hcl
variable "instance_type" {
  description = "AWS EC2 instance type"
  type        = string
  default     = "t2.micro"
}
```

### main.tf

```hcl
resource "aws_instance" "web" {
  ami           = var.ami_id
  instance_type = var.instance_type
}
```

### terraform.tfvars

```hcl
instance_type = "t2.micro"
```

The `ami_id` variable must also be defined before using this resource.

### Benefits

- Reusable configuration.
- Easy environment management.
- Reduces hardcoded values.
- Supports multiple environments.

---

## 10. Terraform Outputs

Outputs display useful information about infrastructure.

### Example

```hcl
output "instance_id" {
  value = aws_instance.web.id
}
```

```hcl
output "instance_public_ip" {
  value = aws_instance.web.public_ip
}
```

### Command

```bash
terraform output
```

---

## 11. Terraform State File

Terraform state stores information about infrastructure resources managed by Terraform.

### State File

```text
terraform.tfstate
```

### Purpose

- Tracks managed resources.
- Maps configuration to real infrastructure.
- Helps determine required changes.
- Supports resource lifecycle management.

### State Storage Types

- Local state
- Remote state

Remote state is commonly used in team environments.

### Important Practice

Never commit state files, credentials or sensitive variable values to GitHub.

---

## 12. Terraform Commands

### Initialize Project

```bash
terraform init
```

Initializes the project and downloads required providers and modules.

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

### Preview Changes

```bash
terraform plan
```

Displays proposed infrastructure changes.

### Apply Changes

```bash
terraform apply
```

Creates or updates infrastructure after approval.

### Display State

```bash
terraform show
```

Displays information about the current state or a saved plan.

### Display Outputs

```bash
terraform output
```

### Destroy Resources

```bash
terraform destroy
```

Deletes managed resources after confirmation.

Use carefully to avoid accidental infrastructure deletion.

---

## 13. Terraform Workflow

```text
Write Configuration
        |
        v
terraform init
        |
        v
terraform fmt
        |
        v
terraform validate
        |
        v
terraform plan
        |
        v
terraform apply
        |
        v
Infrastructure Ready
```

---

# Part 2 – Ansible

## 14. What is Ansible?

Ansible is an open-source automation and configuration management tool.

It is commonly used to automate Linux server administration and application deployment.

### Common Use Cases

- Package installation.
- User and group management.
- Service management.
- Linux patching.
- Configuration file management.
- Application deployment.
- Directory and permission management.

---

## 15. Ansible Architecture

```text
          Control Node
               |
        Inventory + Playbook
               |
          SSH Connection
               |
       -------------------
       |        |        |
    Server 1 Server 2 Server 3
```

### Main Components

- Control Node
- Managed Nodes
- Inventory
- Playbooks
- Modules
- Tasks
- Variables
- Handlers
- Roles

---

## 16. Control Node

The control node is the system from which Ansible commands and playbooks are executed.

For this practical lab, I am using my RHEL 9 virtual machine as the control node.

### Check Ansible Version

```bash
ansible --version
```

---

## 17. Managed Node

A managed node is a server managed by Ansible.

Examples:

- RHEL servers
- Ubuntu servers
- AWS EC2 instances
- Azure Virtual Machines
- GCP Compute Engine instances

Ansible generally uses SSH to communicate with Linux managed nodes.

Ansible is agentless, meaning a dedicated Ansible agent is not required on managed nodes.

---

## 18. Ansible Inventory

An inventory contains the managed servers and their groups.

### inventory.ini

```ini
[webservers]
192.168.1.101
192.168.1.102

[dbservers]
192.168.1.103
```

### Local Lab Inventory

```ini
[local]
localhost ansible_connection=local
```

### Verify Inventory

```bash
ansible-inventory -i inventory.ini --list
```

---

## 19. Ansible Ad-Hoc Commands

Ad-hoc commands are used to perform quick administrative tasks without creating a playbook.

### Check Connectivity

```bash
ansible all -i inventory.ini -m ping
```

### Check Hostname

```bash
ansible all -i inventory.ini -m command -a "hostname"
```

### Check Uptime

```bash
ansible all -i inventory.ini -m command -a "uptime"
```

### Check Disk Usage

```bash
ansible all -i inventory.ini -m command -a "df -h"
```

### Check Memory Usage

```bash
ansible all -i inventory.ini -m command -a "free -m"
```

---

## 20. Ansible Modules

Modules are reusable components that perform specific operations.

| Module | Purpose |
|--------|---------|
| ping | Check connectivity |
| command | Execute commands |
| shell | Execute shell commands |
| dnf | Manage RHEL packages |
| apt | Manage Debian packages |
| service | Manage services |
| user | Manage users |
| group | Manage groups |
| file | Manage files and directories |
| copy | Copy files |
| debug | Display messages |

---

## 21. Ansible Playbook

An Ansible playbook is a YAML file containing automation tasks.

### Example: Apache Installation

```yaml
---
- name: Configure Apache Web Server
  hosts: webservers
  become: true

  tasks:
    - name: Install Apache
      ansible.builtin.dnf:
        name: httpd
        state: present

    - name: Start Apache
      ansible.builtin.service:
        name: httpd
        state: started
        enabled: true
```

### Execute Playbook

```bash
ansible-playbook -i inventory.ini apache.yml
```

### Syntax Check

```bash
ansible-playbook -i inventory.ini apache.yml --syntax-check
```

---

## 22. Ansible Variables

Variables help make playbooks reusable.

```yaml
---
- name: Install Web Package
  hosts: webservers
  become: true

  vars:
    package_name: httpd

  tasks:
    - name: Install package
      ansible.builtin.dnf:
        name: "{{ package_name }}"
        state: present
```

Ansible uses Jinja2 syntax for variable substitution.

---

## 23. Ansible Handlers

Handlers are special tasks triggered when notified by a changed task.

### Example

```yaml
tasks:
  - name: Copy Apache configuration
    ansible.builtin.copy:
      src: httpd.conf
      dest: /etc/httpd/conf/httpd.conf
    notify: Restart Apache

handlers:
  - name: Restart Apache
    ansible.builtin.service:
      name: httpd
      state: restarted
```

### Working

- Ansible checks the configuration file.
- If the file changes, the handler is notified.
- Apache is restarted when the handler runs.
- If the file is unchanged, the handler is not triggered.

---

## 24. Ansible Roles

Roles organize large automation projects into reusable components.

### Role Structure

```text
roles/
└── apache/
    ├── tasks/
    │   └── main.yml
    ├── handlers/
    │   └── main.yml
    ├── defaults/
    │   └── main.yml
    ├── files/
    └── templates/
```

### Benefits

- Reusable automation.
- Better project organization.
- Easy maintenance.
- Modular configuration management.

---

## 25. Ansible Idempotency

Idempotency means running the same automation multiple times without unnecessary changes once the desired state is achieved.

### First Execution

```text
Apache installed successfully.
changed=1
```

### Second Execution

```text
Apache already installed.
changed=0
```

This is an important concept in configuration management.

---

## 26. Ansible Playbook Output

```text
PLAY RECAP
**********************************
localhost : ok=4 changed=0 unreachable=0 failed=0
```

| Status | Meaning |
|--------|---------|
| ok | Task executed successfully |
| changed | System configuration changed |
| unreachable | Managed node could not be reached |
| failed | Task execution failed |
| skipped | Task was skipped |

---

# Part 3 – Terraform vs Ansible

## 27. Comparison

| Feature | Terraform | Ansible |
|---------|-----------|---------|
| Primary purpose | Infrastructure provisioning | Configuration management |
| Language | HCL | YAML |
| File extension | .tf | .yml |
| State management | State file | No equivalent central state file |
| Communication | Provider APIs | SSH and other connections |
| Example | Create EC2 instance | Install Apache |

### Simple Understanding

Terraform creates the infrastructure.

Ansible configures the infrastructure.

---

## 28. Terraform and Ansible Integration

Both tools can work together in a DevOps environment.

```text
Developer
    |
    v
GitHub
    |
    v
Jenkins
    |
    v
Terraform
    |
    v
Infrastructure Provisioning
    |
    v
Ansible
    |
    v
Server Configuration
    |
    v
Application Deployment
```

---

# Part 4 – Practical Implementation

## 29. Lab Environment

- Windows 10
- Hyper-V
- RHEL 9
- Terraform CLI
- Ansible

## 30. Terraform Local Lab

### Create Project Directory

```bash
mkdir -p ~/day32/terraform
cd ~/day32/terraform
```

### Create main.tf

```hcl
variable "project_name" {
  type    = string
  default = "day32-devops"
}

output "project" {
  value = var.project_name
}
```

### Execute Terraform Commands

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform output
```

### Expected Output

```text
project = "day32-devops"
```

### Cleanup

```bash
terraform destroy
```

This local exercise does not create any cloud resources.

---

## 31. Ansible Local Lab

### Create Project Directory

```bash
mkdir -p ~/day32/ansible
cd ~/day32/ansible
```

### Create Inventory

```ini
[local]
localhost ansible_connection=local
```

### Execute Ad-Hoc Commands

```bash
ansible all -i inventory.ini -m ping
ansible all -i inventory.ini -m command -a "hostname"
ansible all -i inventory.ini -m command -a "uptime"
ansible all -i inventory.ini -m command -a "df -h"
ansible all -i inventory.ini -m command -a "free -m"
```

---

## 32. First Ansible Playbook

### first-playbook.yml

```yaml
---
- name: Day 32 - My First Ansible Playbook
  hosts: local

  tasks:
    - name: Display welcome message
      ansible.builtin.debug:
        msg: "Welcome to Terraform and Ansible"

    - name: Check hostname
      ansible.builtin.command: hostname
      changed_when: false

    - name: Check uptime
      ansible.builtin.command: uptime
      changed_when: false
```

### Syntax Validation

```bash
ansible-playbook -i inventory.ini first-playbook.yml --syntax-check
```

### Execute Playbook

```bash
ansible-playbook -i inventory.ini first-playbook.yml
```

---

# Part 5 – Practical Checklist

## Terraform

- [ ] Understand Infrastructure as Code.
- [ ] Understand Terraform architecture.
- [ ] Understand providers.
- [ ] Understand resources.
- [ ] Understand HCL syntax.
- [ ] Verify Terraform installation.
- [ ] Create Terraform project directory.
- [ ] Create main.tf.
- [ ] Define variables.
- [ ] Define outputs.
- [ ] Execute terraform init.
- [ ] Execute terraform fmt.
- [ ] Execute terraform validate.
- [ ] Execute terraform plan.
- [ ] Execute terraform apply.
- [ ] Check Terraform output.
- [ ] Understand Terraform state.
- [ ] Execute terraform destroy in the local lab.

## Ansible

- [ ] Understand Ansible architecture.
- [ ] Understand control and managed nodes.
- [ ] Verify Ansible installation.
- [ ] Create inventory file.
- [ ] Execute ping module.
- [ ] Execute hostname command.
- [ ] Execute uptime command.
- [ ] Execute disk usage command.
- [ ] Execute memory usage command.
- [ ] Create YAML playbook.
- [ ] Execute syntax check.
- [ ] Execute Ansible playbook.
- [ ] Understand playbook output.
- [ ] Understand modules.
- [ ] Understand variables.
- [ ] Understand handlers and idempotency.
- [ ] Understand Terraform vs Ansible.

---

# Part 6 – Key Takeaways

- Terraform automates infrastructure provisioning.
- Ansible automates server configuration.
- Infrastructure as Code improves consistency and repeatability.
- Terraform uses HCL configuration files.
- Ansible uses YAML playbooks.
- Terraform maintains infrastructure state.
- Ansible supports agentless automation.
- Both tools can be integrated into CI/CD pipelines.

---

# Day 32 – Learning Summary

Today, I explored the fundamentals of Terraform and Ansible, including their architecture, configuration files, commands, and practical implementation.

This learning session helped me understand how infrastructure provisioning and configuration management can be automated in a DevOps environment.

---


## Author

DevOps Learning Journey – Day 32

#DevOps #Terraform #Ansible #InfrastructureAsCode #Automation
