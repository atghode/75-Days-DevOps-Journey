
# Day 17 – AWS Security Groups, NACL and SSH

## Overview
As part of my 77-Day DevOps Learning Challenge, I completed Day 17, focusing on AWS network security and secure access to EC2 instances.

Today's learning covered Security Groups, Network Access Control Lists (NACLs), SSH connectivity, and AWS CLI commands.

## Topics Covered

### 1. AWS Security Groups
- Security Groups act as virtual firewalls for EC2 network interfaces.
- They control inbound and outbound traffic.
- Security Groups are stateful.
- They support allow rules only.
- Reviewed common ports:
  - SSH – 22
  - HTTP – 80
  - HTTPS – 443
  - RDP – 3389
  - MySQL – 3306
  - PostgreSQL – 5432
- Learned why SSH access should be restricted to trusted IP addresses using `/32`.

### 2. Network ACLs (NACLs)
- NACLs provide security at the subnet level.
- They are stateless.
- They support both allow and deny rules.
- Rules are evaluated in ascending rule-number order.
- Understood the importance of ephemeral ports for return traffic.

### 3. Security Groups vs NACLs

| Feature | Security Group | NACL |
|---|---|---|
| Level | Network interface | Subnet |
| Type | Stateful | Stateless |
| Rules | Allow only | Allow and Deny |
| Rule evaluation | All applicable rules | Lowest numbered rule first |
| Return traffic | Automatically allowed for tracked connections | Must be explicitly allowed |

### 4. SSH – Secure Remote Access
- Learned how SSH provides secure remote access to Linux servers.
- Reviewed SSH key pairs and private-key protection.
- Practised understanding SSH commands in Windows PowerShell.
- Reviewed common SSH usernames such as `ec2-user` and `ubuntu`.
- Studied common SSH errors:
  - Connection timed out
  - Permission denied (publickey)
  - Connection refused
- Explored AWS Systems Manager Session Manager as an alternative to traditional SSH access.

## Practical Activities Completed

- Verified the existing AWS VPC and networking configuration.
- Created a Security Group named `DevOps-Day17-Web-SG`.
- Configured inbound rules:
  - SSH – TCP 22 from My IP
  - HTTP – TCP 80
  - HTTPS – TCP 443
- Retained the default outbound rules for the lab.
- Created a custom NACL named `DevOps-Day17-Web-NACL`.
- Configured inbound and outbound NACL rules.
- Reviewed subnet associations without changing existing associations.
- Practised AWS CLI commands for inspecting Security Groups and NACLs.
- Reviewed SSH connectivity and troubleshooting procedures.
- Explored Session Manager and its basic requirements.

**Note:** The custom NACL was created and inspected, but it was not associated with existing subnets. No EC2 instance or NAT Gateway was launched as part of this lab.

## Useful AWS CLI Commands

Describe Security Groups:

```bash
aws ec2 describe-security-groups
```

Describe Network ACLs:

```bash
aws ec2 describe-network-acls
```

Describe VPCs:

```bash
aws ec2 describe-vpcs
```

Describe Subnets:

```bash
aws ec2 describe-subnets
```

Describe EC2 Instances:

```bash
aws ec2 describe-instances
```

Check AWS CLI configuration:

```bash
aws configure list
```

## Key Learnings

- Security Groups are stateful and operate at the network-interface level.
- NACLs are stateless and operate at the subnet level.
- SSH access should be restricted to trusted sources.
- NACL rules must account for both incoming and return traffic.
- Session Manager can provide secure server access without requiring inbound SSH access.

## Day 17 Status

- [x] Security Groups concepts
- [x] NACL concepts
- [x] Security Groups vs NACL comparison
- [x] SSH fundamentals
- [x] AWS CLI inspection commands
- [x] Security Group practical configuration
- [x] Custom NACL configuration
- [x] SSH troubleshooting and Session Manager review
- [x] Knowledge test completed

**Status: COMPLETED**

## Next Learning Topic

**Day 18 – Amazon S3 and Static Website Hosting**

Continuing my 77-Day DevOps Learning Challenge, one day at a time.

#DevOps #AWS #AmazonWebServices #AWSSecurity #SecurityGroups #NetworkACL #NACL #SSH #CloudSecurity #CloudComputing #AWSCloud #Linux #SystemAdministration #CloudInfrastructure #LearningInPublic #DevOpsJourney #77DaysOfDevOps
```

### Upload to GitHub

1. Open your DevOps learning repository in VS Code.
2. Create a new file named `Day-17-AWS-Security-Groups-NACL-and-SSH.md`.
3. Paste the documentation and save it.
4. Open the VS Code terminal and run:

```bash
git add Day-17-AWS-Security-Groups-NACL-and-SSH.md
git commit -m "Add Day 17 AWS Security Groups NACL and SSH"
git push origin main
```

<badge color="success">Day 17 learning documentation ready</badge>

Your Day 17 learning progress is **17/77 complete**. The next topic is Day 18 – S3 and Static Website Hosting. <MemoryCite />
