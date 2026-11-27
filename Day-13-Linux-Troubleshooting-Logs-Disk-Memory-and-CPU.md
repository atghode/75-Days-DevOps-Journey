
# Day 13 - Linux Troubleshooting: Logs, Disk, Memory and CPU

## Overview

As part of my 77-Day DevOps Learning Journey, I learned Linux troubleshooting techniques focused on system logs, disk management, memory utilization and CPU monitoring.

Troubleshooting is an essential skill for DevOps Engineers because production servers can experience application failures, high resource utilization, disk space problems and service interruptions.

The objective of this session was to understand how to identify problems, investigate their root causes and apply appropriate solutions.

---

## 1. Learning Objectives

- Understand Linux system logs.
- Explore the `/var/log` directory.
- Learn systemd journal management using `journalctl`.
- Monitor filesystem and directory usage.
- Understand inodes and disk space management.
- Monitor RAM and swap memory.
- Identify memory-consuming processes.
- Monitor CPU utilization and system load.
- Understand disk I/O monitoring.
- Troubleshoot common Linux server problems.

---

## 2. Linux Logs and Log Management

### What are Linux Logs?

Linux logs are records of system activities, application events, authentication attempts, service failures and other operating system events.

Logs help administrators investigate errors and identify the root cause of problems.

### Important Log Directory

```bash
/var/log
```

### Common Linux Log Files

| Log File | Purpose |
|---|---|
| `/var/log/messages` | General system messages |
| `/var/log/secure` | Authentication and security events |
| `/var/log/cron` | Cron job activity |
| `/var/log/boot.log` | Boot-related messages, when available |
| `/var/log/audit/audit.log` | Audit events, when auditd is configured |
| `/var/log/dnf.log` | Package management activity |

Note: Log availability and storage configuration may vary depending on the Linux distribution and system configuration.

### Commands to Read Logs

View log files:

```bash
cat /var/log/messages
```

View the last 20 lines:

```bash
tail -n 20 /var/log/messages
```

Monitor logs continuously:

```bash
tail -f /var/log/messages
```

Search for errors:

```bash
grep -i "error" /var/log/messages
```

Search for failed events:

```bash
grep -i "failed" /var/log/messages
```

Read logs page by page:

```bash
less /var/log/messages
```

---

## 3. journalctl - Systemd Log Management

`journalctl` is used to view and analyze logs collected by the systemd journal.

### Important Commands

View all journal entries:

```bash
sudo journalctl
```

View the latest 50 entries:

```bash
sudo journalctl -n 50
```

View logs from the current boot:

```bash
sudo journalctl -b
```

View logs from the previous boot, if retained:

```bash
sudo journalctl -b -1
```

View error-level and more severe messages:

```bash
sudo journalctl -p err
```

View logs for a specific service:

```bash
sudo journalctl -u sshd
```

View the last 50 SSH service log entries:

```bash
sudo journalctl -u sshd -n 50
```

Monitor logs continuously:

```bash
sudo journalctl -f
```

### Log Priority Levels

| Priority | Meaning |
|---|---|
| 0 | Emergency |
| 1 | Alert |
| 2 | Critical |
| 3 | Error |
| 4 | Warning |
| 5 | Notice |
| 6 | Informational |
| 7 | Debug |

### Real-World Example

If Jenkins fails to start:

```bash
sudo systemctl status jenkins
sudo journalctl -u jenkins -n 50
```

Investigate possible reasons such as:
- Port conflicts.
- Java version issues.
- Permission problems.
- Configuration errors.
- Application startup failures.

---

## 4. Disk Troubleshooting

Disk monitoring is important because applications and services may fail when the server runs out of storage.

### Check Disk Usage

```bash
df -h
```

Displays filesystem capacity and usage in human-readable format.

Check the root filesystem:

```bash
df -h /
```

### Understanding df Output

| Column | Meaning |
|---|---|
| Filesystem | Disk or filesystem name |
| Size | Total capacity |
| Used | Used space |
| Avail | Available space |
| Use% | Percentage consumed |
| Mounted on | Mount location |

### Check Directory Size

```bash
du -sh /var/log
```

Check common directories:

```bash
du -sh /home
du -sh /var
du -sh /tmp
```

Find the largest directories under `/var`:

```bash
sudo du -h --max-depth=1 /var
```

### Find Large Files

Find files larger than 100 MB:

```bash
sudo find /var -type f -size +100M -ls
```

Find the 10 largest files under `/var`:

```bash
sudo find /var -type f -printf '%s %p\n' 2>/dev/null | sort -nr | head -10
```

### Understanding Inodes

An inode stores file metadata, including:
- File ownership.
- Permissions.
- Timestamps.
- File location information.

Check inode usage:

```bash
df -i
```

A filesystem can run out of inodes even when free disk space is available.

### Disk Troubleshooting Process

1. Check disk utilization using `df -h`.
2. Check inode utilization using `df -i`.
3. Identify large directories using `du`.
4. Find large files using `find`.
5. Investigate the reason for storage consumption.
6. Apply an appropriate cleanup or log-rotation procedure.
7. Verify the available space again.

Important: Never blindly delete files from system or application directories. Identify their purpose and use a safe cleanup procedure.

---

## 5. Memory Troubleshooting

### What is RAM?

RAM stands for Random Access Memory.

It is temporary working memory used by the operating system and running applications.

### What is Swap Memory?

Swap is disk space used as an extension of RAM when physical memory is under pressure.

### Check Memory Usage

```bash
free -h
```

Important columns:

| Column | Meaning |
|---|---|
| total | Total memory |
| used | Used memory |
| free | Completely unused memory |
| shared | Shared memory |
| buff/cache | Buffer and cache memory |
| available | Estimated memory available for applications |

Important: Low free memory does not automatically mean the server has a memory problem. Linux uses available memory for caching. Pay attention to the available memory value.

### Monitor Memory Continuously

```bash
watch -n 2 free -h
```

### Check Swap Usage

```bash
swapon --show
```

### Identify Memory-Consuming Processes

```bash
ps aux --sort=-%mem | head -10
```

### Check Memory Statistics

```bash
vmstat 2 5
```

Important fields:
- `r` - Processes waiting for CPU.
- `free` - Free memory.
- `si` - Memory swapped in.
- `so` - Memory swapped out.
- `us` - CPU time spent in user processes.
- `sy` - CPU time spent in kernel processes.
- `id` - CPU idle time.
- `wa` - CPU time waiting for I/O.

---

## 6. CPU Troubleshooting

### What is CPU?

CPU stands for Central Processing Unit.

It executes instructions and performs calculations for the operating system and applications.

High CPU utilization can affect application performance and server responsiveness.

### Monitor CPU Usage

```bash
top
```

Useful keys inside `top`:

| Key | Purpose |
|---|---|
| P | Sort by CPU usage |
| M | Sort by memory usage |
| 1 | Display individual CPU cores |
| q | Exit |

### Identify CPU-Consuming Processes

```bash
ps aux --sort=-%cpu | head -10
```

### Check CPU Information

```bash
lscpu
```

### Check System Load Average

```bash
uptime
```

Load average represents the average system load over:
- Last 1 minute.
- Last 5 minutes.
- Last 15 minutes.

Load average is not the same as CPU utilization. Interpret it according to the number of CPU cores and workload.

### Check Disk I/O Performance

```bash
iostat -xz 2 5
```

The `iostat` command is provided by the `sysstat` package.

Install it on RHEL 9 if required:

```bash
sudo dnf install sysstat
```

Important fields:
- `await` - Average I/O request time.
- `%util` - Device utilization.
- `r/s` - Read operations per second.
- `w/s` - Write operations per second.

---

## 7. Linux Troubleshooting Command Reference

| Problem | Command |
|---|---|
| View system logs | `journalctl` |
| View service logs | `journalctl -u service_name` |
| Check errors | `journalctl -p err` |
| Check disk usage | `df -h` |
| Check inode usage | `df -i` |
| Check directory size | `du -sh directory` |
| Find large files | `find` |
| Check RAM | `free -h` |
| Check swap | `swapon --show` |
| Check memory statistics | `vmstat` |
| Monitor CPU | `top` |
| Find CPU-consuming processes | `ps aux --sort=-%cpu` |
| Check system load | `uptime` |
| Check CPU details | `lscpu` |
| Check disk I/O | `iostat` |

---

## 8. Practical Lab - RHEL 9

All practical exercises were designed for my RHEL 9 Linux virtual machine.

### Task 1: Check System Information

```bash
hostnamectl
uptime
date
who
```

### Task 2: Inspect System Logs

```bash
sudo journalctl -n 30
sudo journalctl -p err -n 20
sudo journalctl -u sshd -n 20
ls -lh /var/log
```

### Task 3: Check Disk Usage

```bash
df -h
df -h /
df -i
sudo du -h --max-depth=1 /var
```

### Task 4: Check Memory Usage

```bash
free -h
swapon --show
ps aux --sort=-%mem | head -10
vmstat 2 5
```

### Task 5: Check CPU Usage

```bash
top
ps aux --sort=-%cpu | head -10
lscpu
uptime
```

### Task 6: Check Disk I/O

```bash
command -v iostat
iostat -xz 2 5
```

If `iostat` is not installed, install the `sysstat` package if needed.

---

## 9. Real-World DevOps Troubleshooting Scenarios

### Scenario 1: Website Is Not Working

Check service status:

```bash
systemctl status nginx
```

Check service logs:

```bash
sudo journalctl -u nginx -n 50
```

Check disk and memory:

```bash
df -h
free -h
```

Possible causes:
- Nginx service failure.
- Configuration error.
- Disk space exhausted.
- Memory shortage.
- Application dependency failure.

### Scenario 2: Disk Space Is 100% Full

```bash
df -h
df -i
sudo du -h --max-depth=1 /var
sudo find /var -type f -size +100M -ls
```

Investigate large log files, backups and application-generated files before cleanup.

### Scenario 3: Linux Server Is Slow

```bash
uptime
top
free -h
vmstat 2 5
```

Possible causes:
- High CPU utilization.
- Memory pressure.
- Excessive swapping.
- Disk I/O bottleneck.
- Too many running processes.

### Scenario 4: Application Suddenly Stopped

```bash
systemctl status application.service
sudo journalctl -u application.service -n 50
df -h
```

Possible causes:
- Application crash.
- Configuration problem.
- Permission issue.
- Port conflict.
- Resource exhaustion.

---

## 10. Professional Troubleshooting Approach

A DevOps Engineer should follow a systematic troubleshooting process.

1. Understand the problem.
2. Collect logs and system information.
3. Identify the root cause.
4. Apply a safe and appropriate fix.
5. Validate the solution.
6. Document the incident and prevention steps.

Never randomly restart services or kill processes without investigating the cause.

---

## 11. Interview Questions

1. What are Linux logs?
2. Where are Linux log files stored?
3. What is journalctl?
4. How do you check the last 50 system log entries?
5. How do you check logs for a particular service?
6. What is the difference between `df` and `du`?
7. How do you check filesystem disk usage?
8. What is an inode?
9. What is RAM?
10. What is swap memory?
11. How do you check memory usage?
12. What is the purpose of vmstat?
13. How do you identify CPU-consuming processes?
14. What is load average?
15. How do you check disk I/O performance?
16. How would you troubleshoot a slow Linux server?

---

## 12. Key Takeaways

- Linux logs help identify system and application failures.
- `journalctl` is essential for systemd log troubleshooting.
- `df` and `du` help investigate disk space.
- Inode exhaustion can prevent file creation.
- `free` and `vmstat` help monitor memory.
- `top` and `ps` help identify CPU-consuming processes.
- `uptime` helps understand system load.
- `iostat` helps investigate disk I/O.
- Root cause analysis is more important than applying random fixes.

---

## 13. Day 13 Practical Completion Checklist

- [ ] Checked system information.
- [ ] Viewed system logs using journalctl.
- [ ] Checked SSH service logs.
- [ ] Inspected the /var/log directory.
- [ ] Checked filesystem usage using df -h.
- [ ] Checked inode usage using df -i.
- [ ] Identified large directories using du.
- [ ] Checked RAM using free -h.
- [ ] Identified memory-consuming processes.
- [ ] Checked CPU usage using top.
- [ ] Identified CPU-consuming processes.
- [ ] Checked system load average.
- [ ] Completed the knowledge quiz.

---

## Day 13 - Learning Summary

**Topic:** Linux Troubleshooting - Logs, Disk, Memory and CPU

**Environment:** RHEL 9 Linux Virtual Machine

**Learning Focus:** Linux System Administration, Resource Monitoring and Troubleshooting.

**Status:** Lesson Delivered - Practical Assessment Pending

**Next Topic:** Day 14 - AWS Introduction: IAM and EC2

---

*This documentation is part of my 77-Day DevOps Learning Journey.*
