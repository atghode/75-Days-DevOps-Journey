
# Day 19/77 – AWS Load Balancer and Auto Scaling

## Overview

Today, I learned about two important AWS services:

1. **Elastic Load Balancing (ELB)**
2. **Amazon EC2 Auto Scaling**

These services help build scalable, highly available and reliable cloud applications.

I explored how incoming application traffic is distributed across multiple EC2 instances and how Auto Scaling adjusts EC2 capacity based on application demand.

**AWS Region:** `ap-south-1` (Asia Pacific – Mumbai)

---

## 1. Topics Covered

- Introduction to Elastic Load Balancing (ELB)
- Application Load Balancer (ALB)
- Network Load Balancer (NLB)
- Gateway Load Balancer (GWLB)
- Classic Load Balancer (CLB)
- Layer 4 and Layer 7 Load Balancing
- Listeners and Listener Rules
- Target Groups
- Health Checks
- EC2 Auto Scaling
- Launch Templates
- Auto Scaling Groups (ASG)
- Minimum, Desired and Maximum Capacity
- Scaling Policies
- CloudWatch Metrics
- High Availability and Availability Zones
- AWS CLI commands for Load Balancing and Auto Scaling

---

## 2. What is Elastic Load Balancing?

Elastic Load Balancing is an AWS service that automatically distributes incoming application traffic across multiple registered targets, such as EC2 instances.

### Why do we need a Load Balancer?

Consider an application running on a single EC2 instance.

If thousands of users access the application simultaneously, the server may become overloaded.

A Load Balancer distributes incoming requests across multiple servers.

### Benefits

- Distributes incoming application traffic.
- Improves application availability.
- Helps prevent server overload.
- Performs health checks on registered targets.
- Supports HTTP and HTTPS traffic.
- Helps applications handle increased traffic.

---

## 3. Types of AWS Load Balancers

| Load Balancer | OSI Layer | Main Use Case |
|---|---|---|
| Application Load Balancer (ALB) | Layer 7 | HTTP and HTTPS applications |
| Network Load Balancer (NLB) | Layer 4 | TCP, UDP and TLS traffic |
| Gateway Load Balancer (GWLB) | Layer 3 | Network security appliances |
| Classic Load Balancer (CLB) | Layer 4 and Layer 7 | Legacy applications |

### Application Load Balancer (ALB)

ALB operates at the Application Layer (Layer 7).

Features:

- Supports HTTP and HTTPS.
- Routes traffic based on URL paths.
- Supports host-based routing.
- Supports listener rules.
- Works with Target Groups.
- Performs health checks.

Example:

- `/api` → API Target Group
- `/shop` → Shopping Website Target Group

### Network Load Balancer (NLB)

NLB operates at Layer 4.

Features:

- Supports TCP, UDP and TLS.
- Designed for high performance.
- Handles high volumes of network traffic.
- Provides low-latency traffic distribution.

### Gateway Load Balancer (GWLB)

GWLB operates at Layer 3.

Features:

- Used with virtual network appliances.
- Supports firewall deployments.
- Helps scale network security infrastructure.

### Classic Load Balancer (CLB)

CLB is an older generation of AWS Load Balancer, primarily used in legacy environments.

---

## 4. Important ALB Components

### Listener

A listener checks for incoming connection requests on a configured protocol and port.

Common listener ports:

| Protocol | Port |
|---|---|
| HTTP | 80 |
| HTTPS | 443 |

### Target Group

A Target Group contains registered targets where the Load Balancer forwards incoming traffic.

Example:

- Target Group: `DevOps-Day19-TG`
- Target 1: EC2 Instance 1
- Target 2: EC2 Instance 2
- Protocol: HTTP
- Port: 80

### Health Check

Health Checks monitor the health of registered targets.

Example configuration:

- Protocol: HTTP
- Port: Traffic Port
- Path: `/`
- Success Code: `200`

If a target becomes unhealthy, the Load Balancer stops routing new requests to it when healthy alternatives are available.

---

## 5. What is Amazon EC2 Auto Scaling?

Amazon EC2 Auto Scaling automatically increases or decreases the number of EC2 instances according to application demand and configured capacity.

### Benefits

- Automatically adjusts EC2 capacity.
- Helps maintain application availability.
- Replaces unhealthy instances when configured to do so.
- Supports changing application workloads.
- Helps optimize infrastructure costs.

### Real-World Example

Imagine an e-commerce website.

| Situation | Required EC2 Instances |
|---|---:|
| Normal Traffic | 2 |
| High Traffic | 5 |
| Low Traffic | 2 |

During a festival sale, Auto Scaling can launch additional EC2 instances.

When traffic decreases, it can remove extra instances while respecting the configured capacity limits.

---

## 6. Important Auto Scaling Components

### A. Launch Template

A Launch Template contains the configuration required to launch EC2 instances.

It can include:

- Amazon Machine Image (AMI)
- Instance Type
- Key Pair
- Security Groups
- EBS Storage
- IAM Instance Profile
- User Data Script

Example:

A Launch Template can define an EC2 instance with Amazon Linux and Apache installed.

Auto Scaling uses this template to launch additional instances.

### B. Auto Scaling Group (ASG)

An Auto Scaling Group manages a collection of EC2 instances.

It maintains the required number of instances according to configured capacity.

Important settings:

| Setting | Meaning | Example |
|---|---|---:|
| Minimum Capacity | Lowest number of instances | 2 |
| Desired Capacity | Number of instances to maintain | 2 |
| Maximum Capacity | Highest number of instances allowed | 5 |

### C. Scaling Policies

Scaling Policies define when and how EC2 capacity should change.

Common types:

| Policy | Description |
|---|---|
| Target Tracking | Maintains a selected metric around a target value |
| Step Scaling | Adds or removes capacity in steps |
| Simple Scaling | Scales based on CloudWatch alarms |
| Scheduled Scaling | Changes capacity at scheduled times |

Example:

A Target Tracking policy can maintain average CPU utilization around 50%.

When workload increases, Auto Scaling can add EC2 instances.

When workload decreases, Auto Scaling can remove additional instances.

---

## 7. CloudWatch and Auto Scaling

Amazon CloudWatch provides monitoring metrics and alarms.

Important metrics:

- CPU Utilization
- Network In
- Network Out
- Request Count
- Healthy Host Count
- UnHealthy Host Count

CloudWatch metrics can be used by scaling policies to make scaling decisions.

Example:

If CPU utilization remains above the configured target, Auto Scaling may launch additional instances.

---

## 8. How Load Balancer and Auto Scaling Work Together

The Load Balancer and Auto Scaling Group perform different responsibilities.

### Workflow

1. Users access the application.
2. Requests reach the Application Load Balancer.
3. The ALB receives traffic through its listener.
4. Listener rules forward requests to the appropriate Target Group.
5. The Target Group contains EC2 instances managed by the Auto Scaling Group.
6. The ALB routes requests to healthy targets.
7. CloudWatch provides monitoring metrics.
8. Auto Scaling evaluates configured scaling policies.
9. Additional EC2 instances are launched when required.
10. New instances register with the Target Group and become eligible for traffic after passing health checks.

### Key Difference

| Load Balancer | Auto Scaling |
|---|---|
| Distributes incoming traffic | Adjusts EC2 instance capacity |
| Routes requests to registered targets | Launches and terminates EC2 instances |
| Performs target health checks | Maintains desired capacity |
| Improves traffic distribution | Helps manage changing workloads |

---

## 9. High Availability

High Availability means designing an application so that it remains accessible even if some infrastructure components fail.

### Multi-AZ Architecture

An application can run across multiple Availability Zones.

Example:

- Availability Zone A – EC2 instances
- Availability Zone B – EC2 instances
- Application Load Balancer – distributes traffic across both zones
- Auto Scaling Group – manages instance capacity across selected zones

### Benefits

- Reduces dependency on a single Availability Zone.
- Improves application availability.
- Helps handle infrastructure failures.
- Supports automatic instance replacement.

**Important:** High Availability also depends on application architecture, database availability, networking and storage design.

---

## 10. Security Group Configuration

For an ALB-based web application, security groups can be configured as follows.

| Resource | Inbound Rule | Source |
|---|---|---|
| ALB Security Group | HTTP 80 | Internet (`0.0.0.0/0`) for a public HTTP lab |
| EC2 Security Group | HTTP 80 | ALB Security Group |

The EC2 Security Group should allow application traffic from the ALB Security Group rather than exposing the application port directly to everyone.

For production environments, use HTTPS, appropriate certificates and secure access policies.

---

## 11. AWS CLI Commands

### Check AWS Identity

```bash
aws sts get-caller-identity
```

### List Load Balancers

```bash
aws elbv2 describe-load-balancers --region ap-south-1
```

### List Target Groups

```bash
aws elbv2 describe-target-groups --region ap-south-1
```

### Check Target Health

```bash
aws elbv2 describe-target-health \
  --target-group-arn YOUR-TARGET-GROUP-ARN \
  --region ap-south-1
```

### List Auto Scaling Groups

```bash
aws autoscaling describe-auto-scaling-groups \
  --region ap-south-1
```

### List Launch Templates

```bash
aws ec2 describe-launch-templates \
  --region ap-south-1
```

**Note:** Replace `YOUR-TARGET-GROUP-ARN` with the actual Target Group ARN. These commands are used to inspect AWS resources.

---

## 12. Troubleshooting Scenarios

| Problem | Possible Cause | Troubleshooting |
|---|---|---|
| Website not opening | Listener or security group issue | Check listener and security group rules |
| Target unhealthy | Application not responding | Check application service and health check path |
| ALB returns 503 | No healthy registered targets | Check Target Group health |
| EC2 instances not launching | Launch Template or IAM issue | Check ASG activity history |
| Auto Scaling not increasing | Scaling policy or metric issue | Check CloudWatch alarms |
| EC2 receives no traffic | Target registration issue | Check Target Group configuration |

### Linux Troubleshooting Commands

Check Apache service:

```bash
sudo systemctl status httpd
```

Start Apache:

```bash
sudo systemctl start httpd
```

Enable Apache at boot:

```bash
sudo systemctl enable httpd
```

Check listening ports:

```bash
sudo ss -tulnp
```

Test the local website:

```bash
curl -I http://localhost
```

Check firewall configuration:

```bash
sudo firewall-cmd --list-all
```

---

## 13. Practical Learning Checklist

- [ ] Understand the purpose of a Load Balancer.
- [ ] Understand ALB, NLB, GWLB and CLB.
- [ ] Understand Layer 4 and Layer 7 load balancing.
- [ ] Explore listeners and listener rules.
- [ ] Understand Target Groups and registered targets.
- [ ] Understand health check configuration.
- [ ] Understand EC2 Auto Scaling.
- [ ] Understand Launch Templates.
- [ ] Understand Auto Scaling Groups.
- [ ] Understand minimum, desired and maximum capacity.
- [ ] Understand Target Tracking, Step and Scheduled Scaling.
- [ ] Understand how ALB and Auto Scaling work together.
- [ ] Explore the AWS Load Balancers section.
- [ ] Explore Target Groups and health checks.
- [ ] Explore Launch Templates.
- [ ] Explore Auto Scaling Groups.
- [ ] Understand CloudWatch metrics and scaling alarms.
- [ ] Understand security group rules between ALB and EC2.
- [ ] Practise AWS CLI inspection commands.
- [ ] Review AWS costs and safe lab cleanup.

---

## 14. Key Learnings

Through today's learning session, I understood:

1. How AWS distributes incoming application traffic.
2. How Application Load Balancers work.
3. How Target Groups and Health Checks operate.
4. How Launch Templates define EC2 configurations.
5. How Auto Scaling Groups manage EC2 capacity.
6. How scaling policies respond to changing workloads.
7. How CloudWatch supports monitoring and scaling.
8. How Load Balancing and Auto Scaling work together.
9. Why multiple Availability Zones are important for High Availability.
10. How to troubleshoot common Load Balancer and Auto Scaling issues.

---

## Learning Progress

| Detail | Status |
|---|---|
| Day | 19/77 |
| Topic | AWS Load Balancer and Auto Scaling |
| Practical Tasks | Learning / Pending Confirmation |
| Knowledge Test | Pending |
| Overall Progress | 18/77 – 23.38% |
| Status | In Progress |

---

## What's Next?

**Day 20 – RDS and Database Fundamentals**

Next, I will explore Amazon Relational Database Service (RDS), database engines, database deployment, backups, snapshots, Multi-AZ and database connectivity.

---

#DevOps #AWS #ElasticLoadBalancing #AutoScaling #CloudComputing #CloudEngineering #AWSLearning #DevOpsJourney
