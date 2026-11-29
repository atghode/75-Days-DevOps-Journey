
# Day 15 – AWS EC2: AMI, EBS and Snapshots

## Overview

As part of my 77-Day DevOps Learning Journey, I completed a learning session focused on three important AWS EC2 concepts:

1. Amazon Machine Image (AMI)
2. Elastic Block Store (EBS)
3. EBS Snapshots

The objective was to understand how AWS manages EC2 server images, persistent storage, backups and recovery.

---

## 1. Amazon Machine Image (AMI)

AMI stands for Amazon Machine Image.

An AMI is a template used to launch EC2 instances.

### Topics Covered

- What is an AMI?
- AWS-provided AMIs.
- AWS Marketplace AMIs.
- Community AMIs.
- Custom AMIs.
- Creating a Custom AMI from an EC2 instance.
- Launching multiple EC2 instances using the same AMI.

### Key Learning

A Custom AMI helps create multiple EC2 instances with a consistent operating system, installed software and server configuration.

### AMI vs EC2

| AMI | EC2 |
|---|---|
| Server template | Virtual server |
| Used to launch instances | Runs applications |
| Reusable image | Created using an AMI or other supported launch source |

---

## 2. Amazon Elastic Block Store (EBS)

EBS stands for Elastic Block Store.

It is a persistent block-level storage service designed for EC2 instances.

### Topics Covered

- EBS fundamentals.
- Persistent block storage.
- Root Volume vs Additional Volume.
- Attaching and detaching volumes.
- Increasing EBS volume size.
- EBS Availability Zone restrictions.
- EBS encryption.

### EBS Volume Types

| Volume Type | Purpose |
|---|---|
| gp3 | General-purpose SSD |
| io2 | High-performance SSD |
| st1 | Throughput-optimized HDD |
| sc1 | Cold HDD |

### EBS vs Instance Store

| EBS | Instance Store |
|---|---|
| Persistent storage | Temporary local storage |
| Exists independently of EC2 | Tied to the underlying host |
| Supports snapshots | No native EBS snapshots |
| Suitable for persistent data | Suitable for temporary data |

### Important Learning

An EBS volume must be in the same Availability Zone as the EC2 instance to which it is directly attached.

A snapshot can be used to create a new volume in another Availability Zone.

---

## 3. Linux Storage Management

Learned how Linux identifies and manages storage devices attached to an EC2 instance.

### Important Commands

Check available disks:

```bash
lsblk
```

Check filesystem information:

```bash
lsblk -f
```

Check disk usage:

```bash
df -hT
```

Check mount points:

```bash
findmnt
```

Check filesystem UUID:

```bash
sudo blkid
```

Check disk partitions:

```bash
sudo fdisk -l
```

View persistent mount configuration:

```bash
cat /etc/fstab
```

### Important Storage Operations

The general process for preparing a new, empty EBS volume is:

1. Identify the attached disk.
2. Confirm that it contains no required data.
3. Create a filesystem if necessary.
4. Create a mount point.
5. Mount the filesystem.
6. Configure persistent mounting when required.

Example commands for a confirmed empty disk:

```bash
sudo mkfs -t xfs /dev/DEVICE_NAME

sudo mkdir -p /data

sudo mount /dev/DEVICE_NAME /data

df -hT
```

**Important:** `mkfs` formats a disk and can destroy existing data. Always identify the correct device and verify that it is empty before running it.

---

## 4. EBS Snapshots

An EBS Snapshot is a point-in-time backup of an EBS volume.

### Topics Covered

- What is an EBS Snapshot?
- Why snapshots are required.
- Incremental snapshots.
- Creating snapshots.
- Restoring volumes from snapshots.
- Using snapshots for backup and disaster recovery.

### Benefits of Snapshots

- Data backup.
- Disaster recovery.
- Data restoration.
- Creating new EBS volumes.
- Copying data to another Availability Zone.
- Supporting backup strategies.

### Incremental Snapshot

AWS EBS snapshots are incremental.

The first snapshot captures the required volume data. Subsequent snapshots store changed blocks while AWS maintains the data needed to restore each snapshot.

### Snapshot Restoration Process

1. Open EC2 Console.
2. Navigate to Elastic Block Store → Snapshots.
3. Select the required snapshot.
4. Choose Create Volume from Snapshot.
5. Select the required Availability Zone.
6. Create the new volume.
7. Wait until the volume becomes available.
8. Attach it to a compatible EC2 instance.
9. Identify and mount the filesystem in Linux.
10. Validate the recovered data.

**Important:** For production databases and active applications, snapshots should be coordinated with application-level backup and consistency procedures.

---

## 5. AMI vs EBS vs Snapshot

| Feature | AMI | EBS | Snapshot |
|---|---|---|---|
| Purpose | Launch EC2 instances | Store data | Back up EBS data |
| Type | Machine image | Block storage | Point-in-time backup |
| Used for | Server creation | Application and OS storage | Data recovery |
| Can launch EC2 | Yes | No, not directly | No, but can create a volume |

### Easy Way to Remember

- AMI = Server Template
- EBS = Storage Disk
- Snapshot = Backup

---

## 6. AWS CLI – EBS Commands

AWS CLI helps manage AWS resources from the command line.

Check AWS CLI version:

```bash
aws --version
```

List EBS volumes:

```bash
aws ec2 describe-volumes
```

Display volume ID, size, type and state:

```bash
aws ec2 describe-volumes \
  --query "Volumes[*].[VolumeId,Size,VolumeType,State]" \
  --output table
```

List snapshots owned by the current account:

```bash
aws ec2 describe-snapshots --owner-ids self
```

Create an EBS snapshot:

```bash
aws ec2 create-snapshot \
  --volume-id vol-xxxxxxxx \
  --description "DevOps Day 15 backup"
```

Describe a snapshot:

```bash
aws ec2 describe-snapshots \
  --snapshot-ids snap-xxxxxxxx
```

Create a volume from a snapshot:

```bash
aws ec2 create-volume \
  --snapshot-id snap-xxxxxxxx \
  --availability-zone ap-south-1a \
  --volume-type gp3
```

**Note:** Replace example resource IDs with actual IDs. These commands require suitable IAM permissions. Commands that create resources can incur AWS charges.

---

## 7. EBS Troubleshooting

Useful commands for identifying storage problems:

| Command | Purpose |
|---|---|
| `lsblk` | Identify disks |
| `lsblk -f` | Check filesystems |
| `df -hT` | Check disk usage and filesystem type |
| `findmnt` | Check mounted filesystems |
| `blkid` | Check filesystem UUIDs |
| `dmesg \| tail -50` | Inspect recent kernel messages |
| `fdisk -l` | Inspect disk partitions |

### Common Issues

**Volume not visible:**
- Check whether the volume is attached.
- Verify the instance and Availability Zone.
- Run `lsblk`.

**Volume not mounted:**
- Check filesystem information.
- Confirm the correct device.
- Verify the mount point.

**Mount fails after reboot:**
- Check `/etc/fstab`.
- Verify the filesystem UUID.
- Test with `sudo mount -a`.

**Disk full:**
- Check `df -hT`.
- Investigate large directories using `du -sh`.

---

## 8. Real-World DevOps Scenario

Imagine an e-commerce application running on AWS EC2.

Its infrastructure includes:

- EC2 instance running the application.
- Root EBS volume containing Linux.
- Additional EBS volume containing application data.
- EBS snapshots for backup.
- Custom AMI for launching replacement servers.

If the application server fails, a DevOps Engineer can:

1. Launch a replacement EC2 instance from a suitable AMI.
2. Restore the required data volume from an EBS snapshot.
3. Attach the restored volume.
4. Mount the filesystem.
5. Validate application files and configurations.
6. Start the application.
7. Perform health checks.

This process supports infrastructure recovery and business continuity.

---

## 9. Important Security and Cost Considerations

- Enable EBS encryption where appropriate.
- Protect snapshots and restrict access to them.
- Follow least-privilege IAM permissions.
- Keep backups according to a defined retention policy.
- Regularly test recovery procedures.
- Remove unused resources only after approval.
- Remember that EBS volumes can incur charges even when EC2 instances are stopped.
- Snapshot storage can also incur charges.
- Review AWS billing and resource usage regularly.

---

## 10. Interview Questions

1. What is an AMI?
2. What is the difference between AMI and EC2?
3. What is EBS?
4. What are the different EBS volume types?
5. What is the difference between gp3 and io2?
6. What is the difference between EBS and Instance Store?
7. What is an EBS Snapshot?
8. What is an incremental snapshot?
9. Can an EBS volume be attached across Availability Zones?
10. How do you mount an EBS volume in Linux?
11. What is the purpose of `/etc/fstab`?
12. How can you restore an EBS volume from a snapshot?

---

## 11. Day 15 Practical Learning Checklist

- [ ] Understand AMI fundamentals.
- [ ] Explore AWS-provided and Custom AMIs.
- [ ] Understand how to create a Custom AMI.
- [ ] Understand AMI vs EC2 vs EBS.
- [ ] Understand EBS fundamentals.
- [ ] Identify gp3, io2, st1 and sc1.
- [ ] Understand Root Volume vs Additional Volume.
- [ ] Understand Availability Zone restrictions.
- [ ] Explore EBS Volumes in AWS Console.
- [ ] Practise Linux storage inspection commands.
- [ ] Understand filesystem formatting and mounting.
- [ ] Understand UUID and `/etc/fstab`.
- [ ] Understand EBS Snapshots.
- [ ] Understand incremental snapshots.
- [ ] Explore snapshot creation.
- [ ] Understand volume restoration.
- [ ] Understand EBS resizing and detaching.
- [ ] Explore AWS CLI EBS commands.
- [ ] Understand storage troubleshooting.
- [ ] Review interview questions.

---

## 12. Key Takeaways

Today's learning helped me understand how AWS EC2 instances use machine images, persistent block storage and snapshots.

The most important takeaway:

**AMI helps create servers, EBS provides storage, and Snapshots help protect data.**

These concepts are essential for cloud infrastructure management, backup planning and disaster recovery.

---

## Learning Progress

**Day 15/77 – Learning Session**

Topic: AWS EC2 – AMI, EBS and Snapshots

Next Topic: Day 16 – AWS VPC, Subnets and Route Tables

Continuing my journey towards becoming a skilled DevOps Engineer.

#DevOps #AWS #AmazonEC2 #AWSStorage #EBS #CloudComputing #Linux #CloudInfrastructure #DevOpsEngineer #LearningInPublic
