Day 21 - AWS CloudWatch and Monitoring
Overview
Today I learned about Amazon CloudWatch, monitoring fundamentals, metrics, logs, alarms, dashboards, EC2 monitoring, CloudWatch Agent, SNS notifications, AWS service monitoring, and infrastructure troubleshooting.
Learning Objectives
Understand Amazon CloudWatch and its purpose.

Learn CloudWatch Metrics, Logs, Alarms and Dashboards.

Understand CloudWatch alarm states.

Learn EC2 monitoring and system-level metrics.

Understand CloudWatch Agent and additional monitoring.

Explore monitoring of AWS services such as EC2, EBS, RDS and Load Balancers.

Understand Amazon SNS notifications.

Learn CloudWatch Logs and log management.

Understand CloudWatch Dashboards.

Compare CloudWatch, CloudTrail and AWS Config.

Explore CloudWatch using AWS CLI.

Understand EventBridge and event-driven automation.

Learn infrastructure monitoring and troubleshooting.
1. Introduction to Amazon CloudWatch
Amazon CloudWatch is an AWS monitoring and observability service used to monitor AWS resources, applications and infrastructure.

It collects monitoring data in the form of metrics, logs and events.

Main features:
- Metrics monitoring
- Log collection and analysis
- Alarm configuration
- Dashboards
- Automated notifications
- Infrastructure monitoring
2. CloudWatch Metrics
Metrics are numerical measurements collected over time to monitor resource performance and health.

Examples of EC2 metrics:
- CPUUtilization
- NetworkIn
- NetworkOut
- DiskReadOps
- DiskWriteOps
- StatusCheckFailed
Important metric concepts:

Namespace: Container for related metrics, such as AWS/EC2.

Dimension: Name/value pair that identifies a metric.

Period: Time interval over which metric data is collected or aggregated.

Statistic: Method used to calculate metric values.

Common statistics:
- Average
- Sum
- Minimum
- Maximum
- SampleCount
3. CloudWatch Logs
CloudWatch Logs helps collect, store and analyse application and system log data.

Important components:
Component	Description
Log Group	Collection of log streams
Log Stream	Sequence of log events from a source
Log Event	Individual log entry
Retention	Controls how long logs are stored

Examples:
- Application logs
- Linux system logs
- Web server logs
- Application error logs
4. CloudWatch Alarms
CloudWatch Alarms monitor metrics and perform configured actions when thresholds are crossed.

Three alarm states:
State	Description
OK	Metric is within the configured threshold
ALARM	Metric has crossed the configured threshold
INSUFFICIENT_DATA	Not enough data is available to determine the state

Example:

An EC2 CPU alarm can be configured to trigger when CPU utilization remains above 80%.

Alarm actions can include sending notifications through Amazon SNS.
5. CloudWatch Dashboards
CloudWatch Dashboards provide a centralized visual representation of AWS monitoring data.

Benefits:
- Monitor multiple AWS resources.
- Visualize performance metrics.
- Track infrastructure health.
- Identify performance issues.
- View important metrics from one location.
6. CloudWatch Agent
The CloudWatch Agent collects additional metrics from EC2 instances and on-premises servers.

Default EC2 monitoring does not provide guest operating system memory utilization.

CloudWatch Agent can collect:
- Memory utilization
- Disk utilization
- Filesystem usage
- Swap utilization
- Linux and Windows log files
Example Linux commands to check system utilization:
free -h
df -h
top


7. EC2 Monitoring
Amazon EC2 provides monitoring metrics through CloudWatch.

Important metrics:
Metric	Purpose
CPUUtilization	CPU usage
NetworkIn	Incoming network traffic
NetworkOut	Outgoing network traffic
DiskReadOps	Disk read operations
DiskWriteOps	Disk write operations
StatusCheckFailed	Instance or system status check failures

Monitoring helps identify high CPU utilization, network issues and instance health problems.
8. Monitoring Other AWS Services
AWS Service	Important Monitoring Metrics
EC2	CPUUtilization, NetworkIn, NetworkOut
EBS	VolumeReadOps, VolumeWriteOps
RDS	CPUUtilization, DatabaseConnections, FreeStorageSpace
Application Load Balancer	RequestCount, TargetResponseTime, HealthyHostCount
Auto Scaling	GroupInServiceInstances, scaling activity
S3	BucketSizeBytes, NumberOfObjects

Note: Some S3 storage metrics are reported daily, and request metrics may require additional configuration.
9. Amazon SNS Notifications
Amazon SNS stands for Simple Notification Service.

It helps send notifications when CloudWatch alarms trigger configured actions.

Example workflow:

CloudWatch Alarm → SNS Topic → Email Notification

Benefits:
- Email notifications
- Application notifications
- Automated alert delivery
- Integration with other AWS services
10. CloudWatch vs CloudTrail vs AWS Config
Service	Purpose
Amazon CloudWatch	Infrastructure monitoring, metrics and logs
AWS CloudTrail	Records AWS account API activity
AWS Config	Tracks resource configuration and compliance

Example:
- CloudWatch: Is my EC2 CPU utilization high?
- CloudTrail: Who stopped the EC2 instance?
- AWS Config: Has the EC2 security group configuration changed?
11. AWS CLI Commands for CloudWatch
Check AWS identity:
aws sts get-caller-identity


Check configured AWS region:
aws configure get region


List EC2 metrics:
aws cloudwatch list-metrics \
--namespace AWS/EC2 \
--region ap-south-1


List RDS metrics:
aws cloudwatch list-metrics \
--namespace AWS/RDS \
--region ap-south-1


Describe CloudWatch alarms:
aws cloudwatch describe-alarms \
--region ap-south-1


List CloudWatch log groups:
aws logs describe-log-groups \
--region ap-south-1


List CloudWatch dashboards:
aws cloudwatch list-dashboards \
--region ap-south-1


Get EC2 CPU utilization statistics:
aws cloudwatch get-metric-statistics \
--namespace AWS/EC2 \
--metric-name CPUUtilization \
--dimensions Name=InstanceId,Value=i-xxxxxxxxxxxxxxxxx \
--start-time 2026-12-07T10:00:00Z \
--end-time 2026-12-07T11:00:00Z \
--period 300 \
--statistics Average \
--region ap-south-1


Replace the sample instance ID and timestamps with valid values for your environment.
12. Amazon EventBridge
Amazon EventBridge is an event-driven service used to build automated responses to events from AWS services and applications.

Important concepts:
- Events
- Event buses
- Rules
- Targets
Example workflow:

AWS Event → EventBridge Rule → Target Action

Difference:
- CloudWatch Alarms primarily monitor metric thresholds.
- EventBridge primarily handles event-driven automation.
13. Infrastructure Troubleshooting
Scenario 1: High EC2 CPU Utilization

Steps:
1. Check CPUUtilization in CloudWatch.
2. Identify resource-intensive processes.
3. Connect to the Linux instance.
4. Run top or ps.
5. Investigate application performance.
Scenario 2: High Disk Utilization

Commands:
df -h
du -sh /var/*
lsblk


Steps:
1. Check filesystem utilization.
2. Identify large directories.
3. Review application and system logs.
4. Clean up unnecessary files after validation.
Scenario 3: RDS Database Performance Issues

Check:
- CPUUtilization
- DatabaseConnections
- FreeStorageSpace
- ReadLatency
- WriteLatency
Review database logs and investigate connection and query performance.

Scenario 4: Unhealthy Load Balancer Targets

Steps:
1. Check HealthyHostCount.
2. Review target group health.
3. Check application service status.
4. Verify health check configuration.
5. Check Security Groups and network connectivity.
14. CloudWatch Monitoring Best Practices
- Configure alarms for critical infrastructure metrics.
- Monitor CPU, memory, disk and network utilization.
- Create dashboards for important resources.
- Configure SNS notifications for critical alarms.
- Set appropriate log retention policies.
- Monitor AWS resource usage and CloudWatch costs.
- Review monitoring data regularly.
- Use CloudWatch Agent where additional system-level metrics are required.
15. Practical Learning Checklist
- Explored Amazon CloudWatch in AWS Console.
- Selected ap-south-1 (Mumbai) region.
- Explored CloudWatch Metrics.
- Understood CloudWatch namespaces and dimensions.
- Explored available EC2 metrics.
- Explored RDS monitoring metrics.
- Reviewed CloudWatch Alarms and alarm states.
- Explored CloudWatch Dashboards.
- Reviewed CloudWatch Logs and Log Groups.
- Understood CloudWatch Agent.
- Studied memory and disk monitoring.
- Explored Amazon SNS notification workflow.
- Compared CloudWatch, CloudTrail and AWS Config.
- Practised AWS CLI CloudWatch commands.
- Explored EventBridge fundamentals.
- Studied infrastructure monitoring scenarios.
- Practised EC2 CPU troubleshooting.
- Practised Linux disk troubleshooting.
- Reviewed RDS monitoring and troubleshooting.
- Studied Load Balancer target health monitoring.
- Reviewed CloudWatch pricing and cost precautions.
Key Takeaways
Amazon CloudWatch is an important AWS monitoring service.

Metrics help track infrastructure performance.

Logs help identify application and system errors.

Alarms help detect threshold breaches and trigger configured actions.

CloudWatch Agent collects additional system-level metrics such as memory and disk utilization.

SNS provides notification integration with CloudWatch Alarms.

CloudTrail records API activity, while AWS Config tracks resource configuration.

Effective monitoring helps maintain infrastructure availability and reliability.
Conclusion
Day 21 helped me understand how Amazon CloudWatch supports AWS infrastructure monitoring, log management, alerting, performance analysis and troubleshooting.

I also explored AWS CLI commands and learned how monitoring data helps DevOps engineers identify and resolve infrastructure issues.

Continuing my 77-day DevOps learning journey, one practical concept at a time!

#AWS #AmazonCloudWatch #CloudWatch #DevOps #CloudComputing #AWSMonitoring #Linux #InfrastructureMonitoring #CloudInfrastructure #ContinuousLearning
