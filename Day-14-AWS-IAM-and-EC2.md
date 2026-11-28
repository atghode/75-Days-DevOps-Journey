
# Day 14 – AWS Introduction: IAM and EC2

## Overview
As part of my 77-Day DevOps Learning Journey, I completed Day 14, focusing on Amazon Web Services (AWS), Identity and Access Management (IAM), and Elastic Compute Cloud (EC2).

The goal was to understand the fundamentals of AWS, learn how to manage access securely, and understand how to work with cloud-based virtual servers.

## 1. AWS Fundamentals

Topics covered:
- Introduction to Amazon Web Services (AWS).
- Cloud computing and its benefits.
- AWS Regions and Availability Zones.
- Overview of commonly used AWS services.
- Understanding the AWS Management Console.

### Important Concepts
- **Region:** A geographical area where AWS operates.
- **Availability Zone:** An isolated location within an AWS Region.
- **EC2:** Provides virtual servers in the cloud.
- **S3:** Object storage service.
- **VPC:** Provides a logically isolated virtual network.

## 2. AWS IAM – Identity and Access Management

IAM helps manage identities and control access to AWS resources.

Topics covered:
- IAM Users
- IAM Groups
- IAM Roles
- IAM Policies
- Root User and MFA
- AWS Managed Policies
- Principle of Least Privilege

### Important Security Practice

Always provide users and services with only the permissions they need.

For example, an EC2 instance can use an IAM Role to access S3 securely without storing permanent AWS access keys on the server.

## 3. Amazon EC2 – Elastic Compute Cloud

EC2 allows us to create and manage virtual servers in AWS.

Topics covered:
- EC2 instances and their purpose.
- Amazon Machine Images (AMI).
- EC2 instance types and families.
- Key pairs and SSH authentication.
- Security Groups and firewall rules.
- EBS volumes and storage.
- EC2 instance lifecycle.

### Important EC2 Concepts

| Component | Purpose |
|---|---|
| AMI | Template used to launch an instance |
| Instance Type | Defines CPU, memory and networking capacity |
| Key Pair | Provides secure login authentication |
| Security Group | Controls network traffic |
| EBS | Provides persistent block storage |
| VPC | Provides network isolation |

## 4. EC2 Instance Lifecycle

Important instance states:
- Pending
- Running
- Stopping
- Stopped
- Shutting-down
- Terminated

### Important Operations
- **Start:** Starts a stopped instance.
- **Stop:** Stops an instance.
- **Reboot:** Restarts an instance.
- **Terminate:** Permanently deletes an instance.

Note: Stopping an instance does not necessarily stop all AWS charges. Attached EBS volumes and other resources may continue to incur costs.

## 5. Practical Learning

During today's practical session, I worked on:

- Exploring AWS Management Console.
- Understanding IAM Users, Groups, Roles and Policies.
- Reviewing AWS managed policies.
- Understanding root-user security and MFA.
- Exploring EC2 AMIs and instance types.
- Understanding Security Group inbound and outbound rules.
- Learning how key pairs work.
- Exploring EBS volumes.
- Practising secure SSH access to a Linux EC2 instance.
- Executing basic Linux commands.

### Linux Commands Practised

```bash
# Check operating system
cat /etc/os-release

# Check hostname
hostname

# Check current user
whoami

# Check CPU information
lscpu

# Check memory usage
free -h

# Check disk usage
df -h

# Check system uptime
uptime

# Check network interfaces
ip addr
```

## 6. AWS CLI Introduction

AWS CLI allows us to manage AWS services through the command line.

Commands explored:

```bash
# Check AWS CLI version
aws --version

# Verify AWS identity
aws sts get-caller-identity

# List EC2 instances
aws ec2 describe-instances

# Display instance ID, state and type
aws ec2 describe-instances \
  --query "Reservations[].Instances[].[InstanceId,State.Name,InstanceType]" \
  --output table
```

Note: AWS CLI commands require AWS CLI installation and appropriate credentials or an attached IAM Role.

## 7. Security Best Practices

- Enable MFA for the AWS root user.
- Avoid using the root account for daily activities.
- Follow the Principle of Least Privilege.
- Never share private SSH keys.
- Avoid opening SSH port 22 to everyone.
- Restrict Security Group access to trusted IP addresses.
- Use IAM Roles instead of hardcoded access keys.
- Monitor AWS resources and billing.

## 8. Key Learnings

Today's most important learning was understanding how AWS IAM and EC2 work together.

I learned that launching a cloud server is only one part of cloud administration. Securing access, managing permissions, controlling network traffic and monitoring resources are equally important.

## 9. Interview Preparation

Some questions I practised:

1. What is AWS?
2. What is the difference between an AWS Region and an Availability Zone?
3. What is IAM?
4. What is the difference between an IAM User and an IAM Role?
5. What is the Principle of Least Privilege?
6. What is Amazon EC2?
7. What is an AMI?
8. What is an EC2 Security Group?
9. What is the difference between Stop and Terminate?
10. What is EBS?

## 10. Day 14 Completion Status

- [x] AWS fundamentals and Regions.
- [x] Availability Zones.
- [x] IAM Users, Groups, Roles and Policies.
- [x] IAM security and least privilege.
- [x] EC2 fundamentals.
- [x] AMI and instance types.
- [x] Key pairs and SSH.
- [x] Security Groups and EBS.
- [x] EC2 lifecycle.
- [x] Practical assignments completed.
- [x] Knowledge assessment completed – 10/10.

## Learning Progress

**Day 14/77 – Completed**

**Next Topic: Day 15 – EC2: AMI, EBS and Snapshots**

Continuing my journey towards becoming a skilled DevOps Engineer.

#DevOps #AWS #AmazonWebServices #AWSEC2 #AWSIAM #CloudComputing #Linux #CloudInfrastructure #DevOpsEngineer #CloudEngineer #AWSCloud #CloudSecurity #SystemAdministration #LearningInPublic #DevOpsJourney
