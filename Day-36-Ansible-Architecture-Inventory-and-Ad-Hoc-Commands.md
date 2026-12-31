# Day 36 – Ansible Architecture, Inventory and Ad-hoc Commands

**77-Day DevOps Challenge | Day 36/77**

## 1. Introduction

On Day 36 of my 77-Day DevOps Challenge, I started learning Ansible, an important automation tool used in DevOps and infrastructure management.

Today's focus was on understanding Ansible architecture, inventory management, modules, and ad-hoc commands.

As a Linux System Administrator, I frequently work with Linux servers, package management, user administration, services, permissions, and troubleshooting. Ansible helps automate these administrative activities across multiple servers instead of performing them manually on each machine.

## 2. Learning Objectives

- Understand Ansible and its importance in DevOps.
- Learn Ansible architecture and components.
- Understand Control Node and Managed Nodes.
- Understand agentless architecture.
- Learn static and dynamic inventory.
- Create inventory groups and variables.
- Understand Ansible modules.
- Execute Ansible ad-hoc commands.
- Configure Ansible using `ansible.cfg`.
- Understand SSH connectivity.
- Learn privilege escalation using `become`.
- Understand idempotency.
- Perform basic infrastructure automation.
- Troubleshoot common Ansible errors.

## 3. What is Ansible?

Ansible is an open-source automation and configuration management tool used to automate IT infrastructure tasks.

It helps administrators and DevOps engineers automate:

- Server configuration.
- Package installation.
- User and group management.
- Service management.
- Application deployment.
- File and directory management.
- Cloud infrastructure configuration.
- Server patching.
- Repetitive administrative activities.

### Real-world example

Suppose an organization has 50 Linux servers and needs to install Apache on every server.

**Traditional approach:**
1. Connect to the first server through SSH.
2. Install Apache.
3. Start and enable the service.
4. Repeat the same process on all 50 servers.

**Using Ansible:**

The administrator can execute a single automation command to install Apache across all target servers.

This reduces manual work, saves time, and improves consistency.

## 4. Why Do We Use Ansible?

| Feature | Benefit |
|---|---|
| Automation | Reduces repetitive manual work |
| Agentless | No dedicated Ansible agent required on Linux managed nodes |
| YAML-based | Easy-to-read playbook syntax |
| Configuration Management | Maintains consistent server configurations |
| Scalability | Manages multiple servers centrally |
| Idempotency | Avoids unnecessary changes when supported modules are used |
| SSH Connectivity | Uses SSH for Linux server communication |
| Cloud Integration | Supports AWS, Azure, GCP and other platforms |

## 5. Ansible Architecture and Components

Ansible uses a centralized, agentless architecture.

### 5.1 Control Node

The Control Node is the machine from which Ansible commands and automation tasks are executed.

It contains:
- Ansible software.
- Inventory files.
- Configuration files.
- Playbooks.
- Roles.
- SSH authentication configuration.

Example: A RHEL 9 virtual machine running Ansible.

### 5.2 Managed Nodes

Managed Nodes are the target systems on which Ansible performs administrative operations.

Examples:
- Red Hat Enterprise Linux.
- CentOS.
- Ubuntu.
- Amazon Linux.
- Cloud virtual machines.

Linux managed nodes generally require SSH connectivity and Python for most Ansible modules.

### 5.3 Inventory

Inventory contains information about the systems Ansible manages.

It defines:
- Hostnames.
- IP addresses.
- Server groups.
- SSH usernames.
- Connection settings.
- Host and group variables.

### 5.4 Modules

Modules are reusable units of automation that perform specific operations.

Common Ansible modules:

| Module | Purpose |
|---|---|
| `ping` | Tests Ansible connectivity |
| `command` | Executes commands |
| `shell` | Executes shell commands |
| `copy` | Copies files |
| `file` | Manages files and directories |
| `dnf` | Manages RHEL packages |
| `service` | Manages services |
| `user` | Manages Linux users |
| `group` | Manages Linux groups |
| `setup` | Collects system information |
| `cron` | Manages scheduled jobs |
| `debug` | Displays messages |

### 5.5 Playbooks

Playbooks are YAML files containing automation instructions.

Example:

```yaml
---
- name: Install Apache Web Server
  hosts: all
  become: true

  tasks:
    - name: Install Apache
      ansible.builtin.dnf:
        name: httpd
        state: present
```

Playbooks are useful for repeatable and complex automation tasks.

### 5.6 Plugins

Plugins extend Ansible functionality.

Common plugin categories include:
- Connection plugins.
- Callback plugins.
- Inventory plugins.
- Lookup plugins.
- Filter plugins.

### 5.7 Configuration File

The `ansible.cfg` file controls Ansible's default behavior.

It can define:
- Inventory location.
- Default remote user.
- SSH connection settings.
- Privilege escalation.
- Connection timeout.
- Parallel execution settings.

## 6. Understanding Agentless Architecture

Ansible is called agentless because it does not require a dedicated Ansible agent to be installed on Linux managed nodes.

It primarily uses SSH to communicate with Linux systems.

### Advantages

- No dedicated agent installation.
- Reduced maintenance overhead.
- No separate agent upgrades.
- Uses existing SSH infrastructure.
- Easier server onboarding.
- Lower additional resource consumption.

Windows managed nodes can also be managed using supported connection methods such as WinRM or PSRP.

## 7. Ansible Installation

### Lab Environment

| Component | Configuration |
|---|---|
| Host OS | Windows 10 |
| Virtualization | Hyper-V |
| Guest OS | RHEL 9 |
| RAM | 2 GB |
| CPU | 1 vCPU |
| Automation Tool | Ansible |
| Connection | Localhost / SSH |
| Optional Cloud Lab | AWS EC2 |

### Step 1: Verify operating system

```bash
cat /etc/redhat-release
```

### Step 2: Verify Python

```bash
python3 --version
```

### Step 3: Install Ansible Core

```bash
sudo dnf install ansible-core -y
```

### Step 4: Verify Ansible installation

```bash
ansible --version
```

### Step 5: Verify installed package

```bash
rpm -q ansible-core
```

## 8. Create Ansible Project Directory

Create a dedicated directory for Day 36 practical assignments.

```bash
mkdir -p ~/devops-77-days/day-36-ansible

cd ~/devops-77-days/day-36-ansible
```

Recommended structure:

```text
day-36-ansible/
├── ansible.cfg
├── inventory.ini
├── README.md
├── commands.md
├── output/
└── screenshots/
```

## 9. Configure Ansible

Create the configuration file:

```bash
vi ansible.cfg
```

Add:

```ini
[defaults]
inventory = ./inventory.ini
host_key_checking = True
timeout = 30
forks = 5
```

### Configuration explanation

- `inventory`: Defines the default inventory file.
- `host_key_checking`: Enables SSH host identity verification.
- `timeout`: Defines the connection timeout.
- `forks`: Controls the number of parallel workers.

Verify Ansible configuration:

```bash
ansible --version
```

Display changed configuration values:

```bash
ansible-config dump --only-changed
```

## 10. Ansible Inventory Management

Inventory is one of the most important Ansible components.

It tells Ansible which servers it should manage.

### 10.1 Static Inventory

Static inventory is manually maintained by the administrator.

Create an inventory file:

```bash
vi inventory.ini
```

Example:

```ini
[webservers]
web01 ansible_host=192.168.1.101
web02 ansible_host=192.168.1.102

[dbservers]
db01 ansible_host=192.168.1.103

[appservers]
app01 ansible_host=192.168.1.104
```

The IP addresses are illustrative examples.

### 10.2 Inventory Groups

Groups help organize servers according to their roles.

Examples:
- webservers
- dbservers
- appservers
- production
- development
- testing

### 10.3 Group Variables

Group variables apply to all servers within a particular group.

```ini
[webservers]
web01 ansible_host=192.168.1.101
web02 ansible_host=192.168.1.102

[webservers:vars]
ansible_user=ec2-user
ansible_port=22
```

### 10.4 Host Variables

Host variables apply to a specific managed node.

```ini
[webservers]
web01 ansible_host=192.168.1.101 ansible_user=admin
```

### 10.5 YAML Inventory

Ansible also supports YAML inventory files.

```yaml
all:
  children:
    webservers:
      hosts:
        web01:
          ansible_host: 192.168.1.101
        web02:
          ansible_host: 192.168.1.102

    dbservers:
      hosts:
        db01:
          ansible_host: 192.168.1.103
```

### 10.6 Dynamic Inventory

Dynamic inventory automatically retrieves infrastructure information from external sources.

It is especially useful when managing cloud environments where servers are frequently created and terminated.

Supported environments include:
- AWS EC2.
- Microsoft Azure.
- Google Cloud Platform.
- VMware environments.
- Other supported infrastructure platforms.

### Static vs Dynamic Inventory

| Static Inventory | Dynamic Inventory |
|---|---|
| Manually maintained | Automatically retrieves hosts |
| Suitable for smaller environments | Useful for dynamic environments |
| Simple configuration | Requires external integration |
| Fixed host definitions | Discovers changing infrastructure |
| Easy for beginners | Useful for large-scale automation |

## 11. Create a Localhost Inventory

For initial practical exercises, the same RHEL virtual machine can act as both the Control Node and Managed Node.

Create the inventory:

```bash
vi inventory.ini
```

Add:

```ini
[local]
localhost ansible_connection=local
```

Verify inventory:

```bash
ansible-inventory --list
```

Display inventory groups:

```bash
ansible-inventory --graph
```

List managed hosts:

```bash
ansible all --list-hosts
```

## 12. Understanding Ansible Ad-hoc Commands

Ad-hoc commands are one-line Ansible commands used to perform immediate administrative tasks without creating a playbook.

They are useful for:
- Checking server connectivity.
- Checking system information.
- Managing files.
- Installing packages.
- Starting and stopping services.
- Performing quick administrative operations.

### General syntax

```bash
ansible <host-pattern> -m <module> -a "<arguments>"
```

### Command components

| Option | Description |
|---|---|
| `ansible` | Executes Ansible |
| `all` | Targets all inventory hosts |
| `-m` | Specifies the module |
| `-a` | Specifies module arguments |
| `-i` | Specifies inventory |
| `-u` | Specifies remote username |
| `-b` | Enables privilege escalation |
| `-k` | Prompts for SSH password |
| `-K` | Prompts for privilege escalation password |
| `-v` | Enables verbose output |
| `-C` | Enables check mode where supported |

## 13. Practical Ansible Ad-hoc Commands

### 13.1 Test Ansible Connectivity

```bash
ansible all -m ansible.builtin.ping
```

Expected output:

```text
localhost | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

Note: The Ansible ping module is not an ICMP ping. It checks whether Ansible can connect to the target and execute its module.

### 13.2 Check Hostname

```bash
ansible all -m ansible.builtin.command -a "hostname"
```

### 13.3 Check Operating System

```bash
ansible all -m ansible.builtin.command -a "cat /etc/redhat-release"
```

### 13.4 Check Kernel Version

```bash
ansible all -m ansible.builtin.command -a "uname -r"
```

### 13.5 Check System Uptime

```bash
ansible all -m ansible.builtin.command -a "uptime"
```

### 13.6 Check Disk Utilization

```bash
ansible all -m ansible.builtin.command -a "df -h"
```

### 13.7 Check Memory Utilization

```bash
ansible all -m ansible.builtin.command -a "free -m"
```

### 13.8 Check CPU Information

```bash
ansible all -m ansible.builtin.command -a "lscpu"
```

### 13.9 Gather System Facts

```bash
ansible all -m ansible.builtin.setup
```

System facts include:
- Hostname.
- Operating system.
- Kernel version.
- CPU information.
- Memory information.
- Network interfaces.
- IP addresses.
- System architecture.

Filter distribution-related facts:

```bash
ansible all -m ansible.builtin.setup -a "filter=ansible_distribution*"
```

### 13.10 Display a Custom Message

```bash
ansible all -m ansible.builtin.debug -a "msg=Day 36 Ansible Lab"
```

### 13.11 Create a Directory

```bash
ansible all -m ansible.builtin.file \
-a "path=/tmp/ansible-lab state=directory mode=0755"
```

### 13.12 Create an Empty File

```bash
ansible all -m ansible.builtin.file \
-a "path=/tmp/ansible-lab/test.txt state=touch"
```

### 13.13 Copy Content into a File

```bash
ansible all -m ansible.builtin.copy \
-a "content='Learning Ansible on Day 36' dest=/tmp/ansible-lab/info.txt"
```

### 13.14 Change File Permissions

```bash
ansible all -m ansible.builtin.file \
-a "path=/tmp/ansible-lab/info.txt mode=0644"
```

### 13.15 Verify File Information

```bash
ansible all -m ansible.builtin.command \
-a "ls -l /tmp/ansible-lab"
```

### 13.16 Remove a File

```bash
ansible all -m ansible.builtin.file \
-a "path=/tmp/ansible-lab/test.txt state=absent"
```

### 13.17 Install Apache HTTP Server

```bash
ansible all -m ansible.builtin.dnf \
-a "name=httpd state=present" -b
```

### 13.18 Start Apache Service

```bash
ansible all -m ansible.builtin.service \
-a "name=httpd state=started" -b
```

### 13.19 Enable Apache Service

```bash
ansible all -m ansible.builtin.service \
-a "name=httpd enabled=true" -b
```

### 13.20 Verify Apache Service

```bash
ansible all -m ansible.builtin.command \
-a "systemctl status httpd"
```

### 13.21 Create a Linux Group

```bash
ansible all -m ansible.builtin.group \
-a "name=devops state=present" -b
```

### 13.22 Create a Linux User

```bash
ansible all -m ansible.builtin.user \
-a "name=devopsuser group=devops state=present" -b
```

### 13.23 Verify User Account

```bash
ansible all -m ansible.builtin.command \
-a "id devopsuser"
```

### 13.24 Clean Up Lab Directory

```bash
ansible all -m ansible.builtin.file \
-a "path=/tmp/ansible-lab state=absent"
```

## 14. Command Module vs Shell Module

An important concept in Ansible is understanding the difference between the command and shell modules.

### Command Module

```bash
ansible all -m ansible.builtin.command -a "uptime"
```

The command module executes commands without invoking a shell.

It does not support shell features such as pipes, redirection, or shell expansion.

### Shell Module

```bash
ansible all -m ansible.builtin.shell -a "df -h | grep /"
```

The shell module executes commands through a shell and supports:
- Pipes.
- Redirection.
- Shell variables.
- Command chaining.
- Shell expansion.

### Comparison

| Command Module | Shell Module |
|---|---|
| No shell processing | Executes through a shell |
| Does not support pipes | Supports pipes |
| Does not support shell redirection | Supports redirection |
| Preferred for simple commands | Used when shell features are required |
| Avoids shell interpretation | Requires careful input handling |

**Best practice:** Prefer the command module for simple commands and dedicated Ansible modules for managing system resources. Use the shell module only when shell functionality is necessary.

## 15. Understanding Idempotency

Idempotency is one of the most important concepts in configuration management.

It means that executing the same automation repeatedly should not create unnecessary changes once the desired state has been achieved.

Example:

```bash
ansible all -m ansible.builtin.file \
-a "path=/tmp/devops state=directory"
```

First execution:

```text
changed: [localhost]
```

Second execution:

```text
ok: [localhost]
```

The directory already exists, so Ansible does not need to create it again.

Idempotency is especially useful in production environments because it helps maintain consistent configurations.

## 16. Ansible Privilege Escalation

Some administrative operations require root privileges.

Ansible provides privilege escalation through the `become` mechanism.

Example:

```bash
ansible all -m ansible.builtin.dnf \
-a "name=tree state=present" -b
```

If the sudo password is required:

```bash
ansible all -m ansible.builtin.dnf \
-a "name=tree state=present" -b -K
```

Important options:

- `become`: Enables privilege escalation.
- `become_user`: Specifies the target user.
- `become_method`: Specifies the escalation method.
- `become_ask_pass`: Requests the escalation password.

## 17. Managing Multiple Servers

Ansible supports different host patterns to target specific systems.

### Target all servers

```bash
ansible all -m ansible.builtin.ping
```

### Target a specific group

```bash
ansible webservers -m ansible.builtin.ping
```

### Target a specific server

```bash
ansible web01 -m ansible.builtin.ping
```

### Target multiple groups

```bash
ansible 'webservers:appservers' -m ansible.builtin.ping
```

### Exclude a group

```bash
ansible 'all:!dbservers' -m ansible.builtin.ping
```

These commands assume the corresponding hosts and groups exist in the inventory.

## 18. Ansible with AWS EC2

Ansible can manage AWS EC2 instances using SSH.

Example inventory:

```ini
[ec2servers]
web01 ansible_host=<EC2_PUBLIC_IP>

[ec2servers:vars]
ansible_user=ec2-user
ansible_ssh_private_key_file=~/.ssh/my-key.pem
```

Test connectivity:

```bash
ansible ec2servers -i inventory.ini -m ansible.builtin.ping
```

Check server uptime:

```bash
ansible ec2servers -i inventory.ini \
-m ansible.builtin.command -a "uptime"
```

Important requirements:
- EC2 instance must be running.
- SSH access must be permitted.
- Security group must allow SSH from the authorized Control Node.
- Correct SSH username must be configured.
- Private key must be available and have appropriate permissions.

The SSH username depends on the AMI. Amazon Linux commonly uses `ec2-user`, while Ubuntu commonly uses `ubuntu`.

## 19. Understanding Ansible Execution Results

| Status | Meaning |
|---|---|
| `ok` | Task succeeded without changes |
| `changed` | Task succeeded and made changes |
| `failed` | Task execution failed |
| `unreachable` | Ansible could not connect to the host |
| `skipped` | Task was skipped |

Example:

```text
localhost | CHANGED | rc=0 >>
```

Return codes:
- `rc=0`: Command completed successfully.
- Non-zero return code: Command reported an error or another non-success condition.

## 20. Ansible Troubleshooting

### Issue 1: Host Unreachable

Error:

```text
UNREACHABLE!
```

Possible reasons:
- Incorrect IP address.
- Incorrect SSH username.
- Incorrect private key.
- SSH service unavailable.
- Network connectivity issue.
- Firewall or security group restrictions.

Troubleshooting:

```bash
ansible-inventory --graph
```

```bash
ansible all -m ansible.builtin.ping -vvv
```

### Issue 2: Inventory Not Found

Error:

```text
No inventory was parsed
```

Verify:

```bash
ls -l inventory.ini
```

```bash
ansible-inventory -i inventory.ini --graph
```

### Issue 3: Permission Denied

Possible reason: The task requires elevated privileges.

Solution:

```bash
ansible all -m ansible.builtin.dnf \
-a "name=httpd state=present" -b -K
```

### Issue 4: Python Interpreter Issue

Verify Python:

```bash
python3 --version
```

Check interpreter location:

```bash
which python3
```

### Issue 5: Incorrect Module Arguments

Check module documentation:

```bash
ansible-doc ansible.builtin.file
```

```bash
ansible-doc ansible.builtin.copy
```

```bash
ansible-doc ansible.builtin.dnf
```

### Issue 6: Configuration File Not Loaded

Verify:

```bash
ansible --version
```

```bash
ansible-config dump --only-changed
```

## 21. Real-World DevOps Use Cases

Ansible can be used in production environments for:

- Linux server provisioning.
- Operating system patching.
- Package installation.
- User and group management.
- Application deployment.
- Configuration file management.
- Service management.
- Server health checks.
- Cloud virtual machine configuration.
- Disaster recovery automation.
- VMware guest operating system configuration.
- CI/CD pipeline integration.

## 22. Terraform vs Ansible

Terraform and Ansible are frequently used together in DevOps environments.

| Terraform | Ansible |
|---|---|
| Infrastructure provisioning | Configuration management |
| Creates infrastructure | Configures infrastructure |
| Uses HCL | Uses YAML for playbooks |
| Maintains state | No mandatory central state file |
| Provisions EC2 instances | Installs software on EC2 instances |
| Manages infrastructure resources | Automates OS and application configuration |

### Example use case

1. Terraform provisions an AWS EC2 instance.
2. Ansible connects to the instance.
3. Ansible configures the Linux operating system.
4. Ansible installs required packages.
5. Ansible deploys the application.
6. The application is verified.

This combination helps automate infrastructure provisioning and server configuration.

## 23. Ansible Best Practices

- Maintain separate inventories for development, testing, and production.
- Use meaningful host and group names.
- Prefer dedicated Ansible modules over shell commands.
- Avoid hardcoding passwords and credentials.
- Never commit SSH private keys to GitHub.
- Use privilege escalation only when required.
- Test automation in a lab before production.
- Maintain automation files in version control.
- Use check mode where supported.
- Write idempotent automation.
- Review execution output carefully.
- Use Ansible Vault for secret management.

## 24. Day 36 Practical Assignment Checklist

- [ ] Verify RHEL operating system.
- [ ] Verify Python installation.
- [ ] Install Ansible Core.
- [ ] Verify Ansible version.
- [ ] Understand Ansible architecture.
- [ ] Identify Control Node.
- [ ] Identify Managed Nodes.
- [ ] Create project directory.
- [ ] Create `ansible.cfg`.
- [ ] Create static inventory.
- [ ] Create localhost inventory.
- [ ] Create inventory groups.
- [ ] Configure group variables.
- [ ] Verify inventory hosts.
- [ ] Display inventory graph.
- [ ] Test Ansible ping.
- [ ] Check hostname.
- [ ] Check OS version.
- [ ] Check kernel version.
- [ ] Check uptime.
- [ ] Check disk utilization.
- [ ] Check memory utilization.
- [ ] Check CPU information.
- [ ] Gather system facts.
- [ ] Filter system facts.
- [ ] Execute debug module.
- [ ] Create directory using file module.
- [ ] Create a test file.
- [ ] Copy content using copy module.
- [ ] Modify file permissions.
- [ ] Install Apache using DNF module.
- [ ] Start Apache service.
- [ ] Enable Apache service.
- [ ] Create Linux group.
- [ ] Create Linux user.
- [ ] Verify idempotency.
- [ ] Test verbose execution.
- [ ] Clean up lab resources.

## 25. Key Takeaways

Today's learning helped me understand how Ansible simplifies infrastructure automation through its agentless architecture.

I learned:

- How Ansible communicates with managed nodes.
- The role of Control Nodes and Managed Nodes.
- How to create and manage inventories.
- The difference between static and dynamic inventory.
- How Ansible modules work.
- How to execute ad-hoc commands.
- How to manage packages, users, groups, files, and services.
- How privilege escalation works.
- Why idempotency matters.
- How to troubleshoot basic Ansible issues.

## 26. Learning Experience

The most interesting part of today's learning was understanding how traditional Linux administration tasks can be automated using Ansible.

As a Linux System Administrator, I am already familiar with package management, user administration, services, filesystems, permissions, and troubleshooting.

Ansible provides a way to perform these same administrative activities across multiple servers using centralized automation.

This is an important step in my transition from traditional infrastructure administration toward DevOps engineering.

## 27. Day 36 Summary

| Parameter | Details |
|---|---|
| Challenge | 77-Day DevOps Challenge |
| Day | 36 |
| Topic | Ansible Architecture, Inventory and Ad-hoc Commands |
| Learning Type | Theory and Hands-on |
| Lab Environment | RHEL 9 on Hyper-V |
| Practical Tasks | 38 |
| Knowledge Test | Pending |
| Official Progress | 35/77 (45.5%) |

## 28. Conclusion

Day 36 was an important milestone in my DevOps learning journey.

I gained an understanding of Ansible architecture, inventory management, modules, and ad-hoc commands.

Ansible is a powerful automation tool that helps reduce manual administrative tasks, improve infrastructure consistency, and simplify the management of multiple servers.

I will continue building my Ansible knowledge through practical exercises and real-world infrastructure automation scenarios.

---

### Connect With Me

I am documenting my complete 77-Day DevOps Challenge on GitHub, including practical assignments, commands, troubleshooting, and real-world learning experiences.

**Keep Learning | Keep Practicing | Keep Automating**

### GitHub Commit Message

```text
Day 36: Added Ansible Architecture, Inventory and Ad-hoc Commands
```
