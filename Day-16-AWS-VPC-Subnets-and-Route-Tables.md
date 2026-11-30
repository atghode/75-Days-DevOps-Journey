
# Day 16 - AWS VPC, Subnets and Route Tables

## 1. Introduction

Today's topic: AWS VPC - Subnets and Route Tables.

Amazon Virtual Private Cloud (VPC) allows us to create a logically isolated virtual network inside AWS.

It provides control over:
- IP address ranges
- Subnets
- Route tables
- Internet connectivity
- Network architecture

VPC is one of the fundamental building blocks of AWS networking.

---

## 2. What is AWS VPC?

VPC stands for Virtual Private Cloud.

It is a logically isolated virtual network where we can launch AWS resources such as:

- EC2 instances
- RDS databases
- Load Balancers
- NAT Gateways
- Other AWS resources

### Why do we need VPC?

- Network isolation
- Better security
- IP address management
- Network traffic control
- Public and private resource separation
- Scalable cloud architecture

---

## 3. IP Address and CIDR

CIDR stands for Classless Inter-Domain Routing.

It defines the IP address range of a network.

Examples:

| CIDR | Total IPv4 Addresses |
|---|---:|
| 10.0.0.0/16 | 65,536 |
| 10.0.1.0/24 | 256 |
| 10.0.2.0/24 | 256 |
| 172.16.0.0/16 | 65,536 |
| 192.168.1.0/24 | 256 |

AWS reserves five IPv4 addresses in every subnet.

Therefore, a /24 subnet normally has 251 usable IPv4 addresses.

### Example VPC CIDR

10.0.0.0/16

We can divide it into smaller subnets.

---

## 4. What is a Subnet?

A subnet is a smaller network created inside a VPC.

Example:

VPC CIDR: 10.0.0.0/16

Subnets:

- Public Subnet: 10.0.1.0/24
- Private App Subnet: 10.0.2.0/24
- Private Database Subnet: 10.0.3.0/24

### Types of Subnets

#### Public Subnet

A subnet is considered public when its associated route table contains a route to an Internet Gateway.

Common resources:
- Public-facing web servers
- Internet-facing load balancers
- Bastion hosts

An EC2 instance also needs suitable public IP addressing and security configuration for direct internet communication.

#### Private Subnet

A private subnet does not have a direct route to an Internet Gateway.

Common resources:
- Application servers
- Backend services
- Internal workloads

Private resources can use a NAT Gateway for outbound internet access when required.

#### Database Subnet

Used for database resources such as Amazon RDS.

Database resources should generally not be directly accessible from the public internet.

---

## 5. Availability Zones

An Availability Zone (AZ) is an isolated location within an AWS Region.

Example:

Region: ap-south-1 (Mumbai)

- Availability Zone A
- Availability Zone B

A VPC can span multiple Availability Zones.

An individual subnet belongs to only one Availability Zone.

### Benefits

- High availability
- Fault tolerance
- Better application resilience
- Reduced dependency on one location

---

## 6. What is a Route Table?

A route table contains rules that determine where network traffic should go.

Each route contains:

- Destination: Target IP address range
- Target: Where AWS sends the traffic

### Example Route Table

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | Internet Gateway |

### Local Route

Every VPC route table automatically contains a local route.

Example:

10.0.0.0/16 -> local

It enables communication between resources using the VPC's CIDR range, subject to security controls.

### Default Route

0.0.0.0/0

This represents all IPv4 destinations.

Example:

0.0.0.0/0 -> Internet Gateway

AWS uses the most specific matching route when selecting a route.

---

## 7. Internet Gateway (IGW)

An Internet Gateway enables communication between a VPC and the public internet.

### Requirements for direct public IPv4 connectivity

1. Internet Gateway attached to the VPC.
2. Route table with 0.0.0.0/0 pointing to the Internet Gateway.
3. EC2 instance with a public IPv4 address or Elastic IP.
4. Appropriate security group and network ACL rules.
5. Correct operating system and application configuration.

Example:

0.0.0.0/0 -> igw-xxxxxxxx

---

## 8. NAT Gateway

NAT stands for Network Address Translation.

A NAT Gateway allows resources in private subnets to initiate outbound internet connections without allowing unsolicited internet connections to be initiated directly to those resources.

### Example traffic flow

Private EC2
    |
    v
Private Route Table
    |
    v
NAT Gateway
    |
    v
Internet Gateway
    |
    v
Internet

### Common use cases

- Download software updates
- Install Linux packages
- Connect to external APIs
- Download application dependencies

NAT Gateways have hourly and data-processing charges.

---

## 9. Internet Gateway vs NAT Gateway

| Feature | Internet Gateway | NAT Gateway |
|---|---|---|
| Purpose | VPC internet connectivity | Private resource outbound internet access |
| Attached to | VPC | Created in a subnet |
| Public EC2 IP | Needed for direct public IPv4 access | Not needed on private EC2 |
| Typical use | Public subnet | Private subnet |

---

## 10. Practical VPC Architecture

### Lab configuration

VPC CIDR:
10.0.0.0/16

Public Subnet:
10.0.1.0/24

Private Subnet:
10.0.2.0/24

Internet Gateway:
Attached to VPC

### Public Route Table

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | Internet Gateway |

### Private Route Table

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |

For this basic lab, the private route table does not have an Internet Gateway or NAT Gateway route.

---

## 11. AWS Console Practical Steps

### Step 1: Create VPC

1. Open AWS Management Console.
2. Search for VPC.
3. Open Your VPCs.
4. Click Create VPC.
5. Select VPC only.
6. Enter:

Name: DevOps-Day16-VPC
IPv4 CIDR: 10.0.0.0/16
Tenancy: Default

7. Create VPC.

### Step 2: Create Public Subnet

Name: DevOps-Public-Subnet
CIDR: 10.0.1.0/24
Availability Zone: ap-south-1a

### Step 3: Create Private Subnet

Name: DevOps-Private-Subnet
CIDR: 10.0.2.0/24
Availability Zone: ap-south-1b

### Step 4: Create Internet Gateway

1. Open Internet Gateways.
2. Click Create internet gateway.
3. Name: DevOps-Day16-IGW.
4. Create and attach it to DevOps-Day16-VPC.

### Step 5: Create Public Route Table

Name: DevOps-Public-RT

Associate it with DevOps-Public-Subnet.

Add route:

0.0.0.0/0 -> Internet Gateway

### Step 6: Create Private Route Table

Name: DevOps-Private-RT

Associate it with DevOps-Private-Subnet.

Keep the local route only for this lab.

### Step 7: Verify

Check:
- VPC created successfully
- Both subnets created
- Internet Gateway attached
- Public route table configured
- Private route table configured
- Correct subnet associations

---

## 12. AWS CLI Commands

Prerequisites:
- AWS CLI installed
- AWS credentials configured
- Required IAM permissions

### List VPCs

```bash
aws ec2 describe-vpcs --output table
```

### List Subnets

```bash
aws ec2 describe-subnets --output table
```

### List Route Tables

```bash
aws ec2 describe-route-tables --output table
```

### List Internet Gateways

```bash
aws ec2 describe-internet-gateways --output table
```

### Find a VPC by Name

```bash
aws ec2 describe-vpcs \
  --filters "Name=tag:Name,Values=DevOps-Day16-VPC" \
  --output table
```

### Display Subnet Information

```bash
aws ec2 describe-subnets \
  --query "Subnets[*].[SubnetId,CidrBlock,AvailabilityZone,VpcId]" \
  --output table
```

### Display Route Table Information

```bash
aws ec2 describe-route-tables \
  --output json
```

These are inspection commands and do not create or delete AWS resources.

---

## 13. Common VPC Troubleshooting

### Problem 1: EC2 cannot access the internet

Possible reasons:
- Internet Gateway not attached.
- Missing default route.
- No public IP address.
- Security group blocking traffic.
- Network ACL restrictions.

### Problem 2: Private EC2 cannot download packages

Possible reasons:
- NAT Gateway not configured.
- Missing private subnet route to NAT Gateway.
- NAT Gateway public subnet has no Internet Gateway route.
- Security or DNS configuration problem.

### Problem 3: EC2 instances cannot communicate

Check:
- VPC and subnet details.
- Route tables.
- Security groups.
- Network ACLs.
- Operating system firewall.

### Problem 4: Public subnet is not working

Check:
- Internet Gateway attachment.
- Default route.
- Subnet route table association.
- EC2 public IP addressing.

---

## 14. Important Interview Questions

1. What is AWS VPC?
2. What is a subnet?
3. Difference between public and private subnets?
4. What is CIDR notation?
5. What is an Availability Zone?
6. What is a route table?
7. What is a local route?
8. What does 0.0.0.0/0 mean?
9. What is an Internet Gateway?
10. What is a NAT Gateway?
11. Difference between Internet Gateway and NAT Gateway?
12. Can a VPC span multiple Availability Zones?
13. Can a subnet be associated with multiple route tables?
14. How do you troubleshoot EC2 internet connectivity?
15. How do private EC2 instances access the internet?

---




## 15. Key Takeaways

- VPC creates an isolated virtual network.
- Subnets divide a VPC into smaller networks.
- Public subnets use a route to an Internet Gateway.
- Private subnets do not have a direct Internet Gateway route.
- Route tables control network traffic.
- Internet Gateway enables VPC internet connectivity.
- NAT Gateway provides outbound internet access for private resources.
- Availability Zones help build highly available infrastructure.

---

## 16. Learning Progress

**Day:** 16/77

**Topic:** AWS VPC - Subnets and Route Tables

**Learning Track:** AWS

**Next Topic:** Day 17 - Security Groups, NACL and SSH

#DevOps #AWS #AmazonVPC #CloudComputing #CloudNetworking #LearningInPublic
