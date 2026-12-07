
# Day 20 - AWS RDS and Database Fundamentals

## Overview
Today I learned about Amazon RDS (Relational Database Service), database fundamentals, SQL operations, database availability, backups, security, monitoring, and troubleshooting.

## Learning Objectives

- Understand database, DBMS and RDBMS concepts.
- Learn SQL and CRUD operations.
- Understand Amazon RDS and supported database engines.
- Compare RDS with self-managed databases on EC2.
- Understand DB instances, instance classes, storage and endpoints.
- Learn Multi-AZ deployment and Read Replicas.
- Understand automated backups and manual snapshots.
- Learn database security using VPC and Security Groups.
- Explore RDS monitoring using Amazon CloudWatch.
- Understand database scaling and troubleshooting.

## 1. Database Fundamentals

A database is an organized collection of information that can be stored, accessed and managed.

### DBMS
Database Management System is software used to create and manage databases.

Examples:
- MySQL
- PostgreSQL
- Oracle
- Microsoft SQL Server

### RDBMS
Relational Database Management System stores data in tables containing rows and columns.

## 2. SQL and CRUD Operations

SQL stands for Structured Query Language.

CRUD operations:

| Operation | SQL Command | Purpose |
|---|---|---|
| Create | INSERT | Add records |
| Read | SELECT | Retrieve records |
| Update | UPDATE | Modify records |
| Delete | DELETE | Remove records |

### SQL Practice

```sql
CREATE DATABASE devops_lab;

USE devops_lab;

CREATE TABLE employees (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    department VARCHAR(50)
);

INSERT INTO employees
VALUES (1, 'Amit', 'Linux');

SELECT * FROM employees;

UPDATE employees
SET department = 'Cloud'
WHERE id = 1;

DELETE FROM employees
WHERE id = 1;
```

## 3. Amazon RDS

Amazon RDS is a managed relational database service provided by AWS.

Supported database engines include:

- MySQL
- PostgreSQL
- MariaDB
- Oracle
- Microsoft SQL Server
- Amazon Aurora

### Benefits of Amazon RDS

- Managed database infrastructure
- Automated backup features
- Database monitoring
- High availability options
- Storage scaling options
- Security and encryption features

## 4. RDS vs MySQL on EC2

| Feature | MySQL on EC2 | Amazon RDS |
|---|---|---|
| OS management | User managed | AWS managed |
| Database installation | User managed | AWS provisions engine |
| Backups | User configures | Managed backup features |
| Patching | User managed | AWS maintenance process |
| Database users | User managed | User managed |

## 5. Important RDS Components

- DB Instance: Database environment running the selected engine.
- DB Instance Class: Defines CPU and memory capacity.
- Storage: Stores database information.
- Endpoint: DNS address used to connect to the database.
- Port: Network port used by the database engine.
- Master Username: Initial administrative database account.
- DB Subnet Group: Collection of VPC subnets used by RDS.

### Default Database Ports

| Database | Default Port |
|---|---:|
| MySQL | 3306 |
| PostgreSQL | 5432 |
| Microsoft SQL Server | 1433 |

## 6. Multi-AZ Deployment

Multi-AZ improves database availability.

- Maintains a primary database and standby in separate Availability Zones.
- Supports automatic failover in supported configurations.
- Helps reduce downtime during infrastructure failures.
- Standard Multi-AZ DB instance standby is not intended for normal read traffic.

## 7. Read Replicas

Read Replicas help improve database read scalability.

- Replicate data from a source database.
- Can handle read queries.
- Help reduce read workload on the primary database.
- Replication is generally asynchronous.

### Multi-AZ vs Read Replica

| Multi-AZ | Read Replica |
|---|---|
| High availability | Read scalability |
| Failover | Read traffic distribution |
| Standby database | Readable replica |

## 8. Backup and Recovery

### Automated Backups
- Managed by RDS.
- Support point-in-time recovery where supported.
- Configurable retention period.

### Manual Snapshots
- Created by the user.
- Useful before major database changes.
- Remain until manually deleted.

## 9. RDS Security

Important security practices:

- Use private subnets for database resources.
- Configure restrictive Security Groups.
- Allow database ports only from authorized application resources.
- Enable encryption at rest.
- Use TLS/SSL for encryption in transit.
- Create separate database users with least-privilege permissions.
- Protect database credentials.

Example MySQL Security Group rule:

| Type | Protocol | Port | Source |
|---|---|---:|---|
| MySQL/Aurora | TCP | 3306 | Application Security Group |

## 10. RDS Monitoring with CloudWatch

Important metrics:

- CPUUtilization
- FreeStorageSpace
- FreeableMemory
- DatabaseConnections
- ReadIOPS
- WriteIOPS
- ReadLatency
- WriteLatency

CloudWatch helps identify database performance and resource issues.

## 11. RDS Scaling

### Vertical Scaling
Increase the DB instance class to provide more CPU and memory.

### Storage Scaling
Increase database storage when required. Storage autoscaling is available for supported configurations.

### Read Scaling
Use Read Replicas to distribute read workloads.

## 12. Additional RDS Concepts

- Parameter Groups: Control database engine configuration settings.
- Option Groups: Provide additional engine-specific features.
- Maintenance Window: Preferred time for scheduled maintenance.
- Database Logs: Help troubleshoot errors and performance problems.

## 13. RDS Troubleshooting Commands

### DNS Resolution

```bash
nslookup YOUR-RDS-ENDPOINT
```

### Check MySQL Port Connectivity

```bash
nc -zv YOUR-RDS-ENDPOINT 3306
```

### Connect to MySQL

```bash
mysql -h YOUR-RDS-ENDPOINT -P 3306 -u admin -p
```

### SQL Inspection

```sql
SHOW DATABASES;
SHOW TABLES;
SHOW PROCESSLIST;
SHOW VARIABLES LIKE 'max_connections';
```

## 14. Production Architecture

Example AWS application architecture:

1. Route 53 handles DNS requests.
2. Application Load Balancer distributes traffic.
3. Auto Scaling Group maintains EC2 capacity.
4. EC2 instances run the application.
5. Amazon RDS stores application data.
6. Multi-AZ improves database availability.
7. Read Replicas support read scalability.
8. CloudWatch monitors infrastructure and database metrics.
9. Security Groups control network communication.

## 15. Practical Learning Checklist

- [ ] Explored Amazon RDS in AWS Console.
- [ ] Selected ap-south-1 (Mumbai) region.
- [ ] Explored database creation settings.
- [ ] Identified supported database engines.
- [ ] Explored DB instance classes and storage.
- [ ] Reviewed VPC and DB subnet group settings.
- [ ] Understood Public Access configuration.
- [ ] Explored Security Group settings.
- [ ] Reviewed backup retention settings.
- [ ] Explored Multi-AZ configuration.
- [ ] Reviewed CloudWatch monitoring metrics.
- [ ] Identified endpoint and database ports.
- [ ] Explored snapshots and automated backups.
- [ ] Explored parameter groups and option groups.
- [ ] Practised SQL CRUD operations.
- [ ] Studied RDS troubleshooting scenarios.
- [ ] Reviewed AWS pricing and cleanup precautions.

## Key Takeaways

- Amazon RDS is a managed relational database service.
- Multi-AZ is primarily for high availability.
- Read Replicas are primarily for read scalability.
- Automated backups support point-in-time recovery.
- Security Groups control network access to RDS.
- CloudWatch helps monitor database performance.
- Database security, backups and monitoring are important DevOps responsibilities.

## Conclusion

Day 20 helped me understand how relational databases work in AWS and how Amazon RDS supports database availability, security, backup, monitoring and scalability.

Continuing my 77-day DevOps learning journey, one practical concept at a time!

#AWS #AmazonRDS #DevOps #CloudComputing #MySQL #PostgreSQL #DatabaseAdministration
