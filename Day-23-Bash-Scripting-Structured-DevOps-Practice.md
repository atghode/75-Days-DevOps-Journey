# Day 23 - Bash Scripting: Structured DevOps Practice

## 1. Overview

Bash scripting is an important skill for Linux System Administrators and DevOps Engineers. It helps automate repetitive tasks, reduce manual effort, improve operational efficiency and manage Linux infrastructure.

In this session, I focused on writing structured Bash scripts and applying scripting concepts to practical Linux administration and DevOps automation scenarios.

**Objective:** Learn how to create reusable, maintainable Bash scripts and automate common Linux administration tasks.

## 2. Learning Objectives

By the end of this session, I learned:

- Understand Bash scripting and its importance in DevOps.
- Create and execute structured Bash scripts.
- Work with variables and user input.
- Use command-line arguments.
- Apply conditional statements and loops.
- Create reusable functions and arrays.
- Understand exit codes and error handling.
- Implement logging and debugging.
- Schedule scripts using Cron.
- Build a basic server health monitoring script.

## 3. Introduction to Bash Scripting

Bash stands for Bourne Again Shell. It is a command-line interpreter widely used in Linux systems.

Bash scripting allows us to combine multiple Linux commands into a single script and execute them automatically.

**Why Bash scripting is important in DevOps:**

- Automating repetitive Linux administration tasks.
- Monitoring CPU, memory and disk usage.
- Managing files and directories.
- Automating backups.
- Checking application and service status.
- Supporting deployment and CI/CD processes.
- Performing routine server maintenance.

Example:

```bash
#!/bin/bash

echo "Server Information"
hostname
date
uptime
free -h
df -h
```

This script collects basic server information automatically.

## 4. Bash Script Structure and Execution

A Bash script is a text file that generally uses the `.sh` extension.

Example:

```bash
#!/bin/bash

# My first structured Bash script

echo "Welcome to Day 23 Bash Practice"
echo "Hostname: $(hostname)"
echo "Current User: $(whoami)"
echo "Current Date: $(date)"
```

### Understanding the Shebang

```bash
#!/bin/bash
```

The shebang specifies which interpreter should execute the script.

### Creating and executing a script

```bash
vi hello.sh
```

Execute using Bash:

```bash
bash hello.sh
```

Give execute permission:

```bash
chmod +x hello.sh
```

Execute directly:

```bash
./hello.sh
```

## 5. Variables in Bash

Variables store information that can be reused throughout a script.

Example:

```bash
#!/bin/bash

server_name="Linux-Server-01"
environment="Production"
disk_usage=75

echo "Server Name: $server_name"
echo "Environment: $environment"
echo "Disk Usage: $disk_usage%"
```

**Important rules:**

- Do not use spaces around `=` when assigning values.
- Use `$variable_name` to access a variable.
- Use meaningful variable names.
- Quote variables when appropriate to handle spaces safely.

Example:

```bash
name="Amit"
echo "$name"
```

### Command substitution

Command substitution stores the output of a command in a variable.

```bash
hostname_name=$(hostname)
current_date=$(date)

echo "$hostname_name"
echo "$current_date"
```

## 6. User Input and Command-Line Arguments

### 6.1 Accepting user input

The `read` command accepts input from the user.

```bash
#!/bin/bash

read -p "Enter server name: " server_name
read -p "Enter environment: " environment

echo "Server: $server_name"
echo "Environment: $environment"
```

### 6.2 Command-line arguments

Arguments allow users to pass information directly while executing a script.

Example:

```bash
#!/bin/bash

echo "Script Name: $0"
echo "First Argument: $1"
echo "Second Argument: $2"
echo "Total Arguments: $#"
echo "All Arguments: $@"
```

Execute:

```bash
bash arguments.sh Linux Production
```

Output:

```text
Script Name: arguments.sh
First Argument: Linux
Second Argument: Production
Total Arguments: 2
All Arguments: Linux Production
```

### Important special variables

| Variable | Description |
|---|---|
| `$0` | Script name |
| `$1` | First argument |
| `$2` | Second argument |
| `$#` | Number of arguments |
| `$@` | All arguments |
| `$?` | Exit status of previous command |
| `$$` | Current script process ID |

## 7. Conditional Statements

Conditional statements allow scripts to make decisions based on specific conditions.

Bash supports:

- `if`
- `elif`
- `else`

### Example: Disk usage monitoring

```bash
#!/bin/bash

disk_usage=90

if [ "$disk_usage" -lt 70 ]; then
    echo "Disk Status: NORMAL"

elif [ "$disk_usage" -lt 85 ]; then
    echo "Disk Status: WARNING"

else
    echo "Disk Status: CRITICAL"
fi
```

### Comparison operators

| Operator | Meaning |
|---|---|
| `-eq` | Equal |
| `-ne` | Not equal |
| `-gt` | Greater than |
| `-lt` | Less than |
| `-ge` | Greater than or equal |
| `-le` | Less than or equal |

### File and directory conditions

| Operator | Meaning |
|---|---|
| `-f` | Regular file exists |
| `-d` | Directory exists |
| `-e` | Path exists |
| `-r` | File is readable |
| `-w` | File is writable |
| `-x` | File is executable |

Example:

```bash
if [ -d "/var/log" ]; then
    echo "Log directory exists"
else
    echo "Log directory not found"
fi
```

## 8. Loops in Bash

Loops execute commands repeatedly.

### 8.1 For loop

A for loop is useful for processing multiple servers, files or directories.

Example:

```bash
#!/bin/bash

servers=("web01" "web02" "app01" "db01")

for server in "${servers[@]}"
do
    echo "Checking server: $server"
done
```

### 8.2 While loop

A while loop continues executing as long as its condition remains true.

Example:

```bash
#!/bin/bash

count=1

while [ "$count" -le 5 ]
do
    echo "Attempt: $count"
    count=$((count + 1))
done
```

**Real-world applications:**

- Checking multiple Linux servers.
- Processing log files.
- Retrying failed operations.
- Performing repetitive administration tasks.

## 9. Functions in Bash

Functions help organize scripts and reuse code without repeatedly writing the same commands.

Example:

```bash
#!/bin/bash

check_server() {

    echo "Checking server information"

    hostname
    uptime
    free -h

}

check_server
```

### Function with an argument

```bash
#!/bin/bash

check_directory() {

    directory="$1"

    if [ -d "$directory" ]; then
        echo "$directory exists"
    else
        echo "$directory does not exist"
    fi

}

check_directory "/var/log"
check_directory "/backup"
```

Functions make scripts easier to maintain, understand and troubleshoot.

## 10. Arrays in Bash

An array stores multiple values in a single variable.

Example:

```bash
#!/bin/bash

services=("sshd" "crond" "firewalld")

echo "First Service: ${services[0]}"
echo "All Services: ${services[@]}"
echo "Total Services: ${#services[@]}"
```

**Important:** Bash array indexing starts from `0`.

### Checking multiple services

```bash
#!/bin/bash

services=("sshd" "crond" "firewalld")

for service in "${services[@]}"
do
    if systemctl is-active --quiet "$service"; then
        echo "$service is running"
    else
        echo "$service is not running"
    fi
done
```

This is useful for monitoring multiple Linux services through one script.

## 11. Exit Codes and Error Handling

Exit codes indicate whether a command executed successfully.

| Exit Code | Meaning |
|---|---|
| `0` | Success |
| Non-zero | Failure or another condition |

Example:

```bash
ls /etc
echo $?
```

If the command succeeds, its exit code is normally `0`.

Check a command's exit status:

```bash
ls /wrong-directory
echo $?
```

The command returns a non-zero status because the directory does not exist.

### Checking service status

```bash
#!/bin/bash

if systemctl is-active --quiet sshd; then
    echo "SSH service is running"
else
    echo "SSH service is not running"
fi
```

### Understanding set -euo pipefail

This is a useful safety pattern in Bash scripts.

```bash
set -euo pipefail
```

| Option | Purpose |
|---|---|
| `-e` | Exit on an unhandled command failure |
| `-u` | Treat unset variables as errors |
| `-o pipefail` | Detect failures within pipelines |

These options help catch common scripting errors. However, they do not replace deliberate error checking, because Bash has exceptions to how `-e` behaves.

## 12. Logging in Bash

Logging records script execution and helps administrators troubleshoot problems.

Example:

```bash
#!/bin/bash

LOG_FILE="$HOME/day23-bash/script.log"

mkdir -p "$(dirname "$LOG_FILE")"

log_message() {

    echo "$(date '+%Y-%m-%d %H:%M:%S') - $1" | tee -a "$LOG_FILE"

}

log_message "Script started"
log_message "Checking server status"
log_message "Script completed"
```

View the log:

```bash
cat "$HOME/day23-bash/script.log"
```

**Benefits of logging:**

- Tracks script execution.
- Helps identify failures.
- Supports troubleshooting.
- Maintains operational history.
- Helps monitor scheduled automation.

## 13. Debugging Bash Scripts

Debugging helps identify and correct script errors.

### Syntax validation

```bash
bash -n hello.sh
```

This checks script syntax without executing it.

### Execute with debugging enabled

```bash
bash -x hello.sh
```

The `-x` option displays commands as they execute.

### Debugging inside a script

```bash
set -x
```

Disable debugging:

```bash
set +x
```

### ShellCheck

ShellCheck is a static analysis tool that identifies common shell scripting mistakes.

```bash
shellcheck hello.sh
```

ShellCheck must be installed before using it.

## 14. Scheduling Scripts Using Cron

Cron is a Linux utility used to schedule commands and scripts automatically.

Example: Schedule a server health-check script every day at 9 AM.

View existing cron jobs:

```bash
crontab -l
```

Edit cron jobs:

```bash
crontab -e
```

Example:

```cron
0 9 * * * /home/USER/day23-bash/project/health_check.sh
```

### Cron format

```text
Minute Hour Day Month Weekday Command
```

| Field | Example | Meaning |
|---|---|---|
| Minute | 0 | At minute zero |
| Hour | 9 | At 9 AM |
| Day | * | Every day |
| Month | * | Every month |
| Weekday | * | Every weekday |

Cron is commonly used for:

- Daily backups.
- Log cleanup.
- Server monitoring.
- Scheduled reports.
- Routine maintenance.

Use absolute paths and configure the required environment because cron jobs run with a limited environment.

## 15. Practical Project – Server Health Monitoring

### Project Objective

Create a Bash script that collects basic Linux server information and checks important infrastructure components.

**Monitoring requirements:**

1. Server hostname.
2. Current date and time.
3. CPU load information.
4. Memory utilization.
5. Root filesystem usage.
6. SSH service status.
7. Logging.
8. Overall server health status.

### Step 1: Create the project directory

```bash
mkdir -p ~/day23-bash/project
cd ~/day23-bash/project
```

### Step 2: Create the monitoring script

Create `health_check.sh` and add:

```bash
#!/bin/bash

set -uo pipefail

LOG_FILE="$HOME/day23-bash/project/health.log"

mkdir -p "$(dirname "$LOG_FILE")"

log_message() {
    echo "$(date '+%Y-%m-%d %H:%M:%S') - $1" | tee -a "$LOG_FILE"
}

echo "=================================="
echo "       SERVER HEALTH REPORT"
echo "=================================="

hostname_name=$(hostname)
current_date=$(date)

log_message "Starting server health check"

echo "Hostname       : $hostname_name"
echo "Date           : $current_date"

echo "----------------------------------"
echo "CPU LOAD"
uptime

echo "----------------------------------"
echo "MEMORY USAGE"
free -h

echo "----------------------------------"
echo "DISK USAGE"

disk_usage=$(df -P / | awk 'NR==2 {gsub("%","",$5); print $5}')

echo "Root Disk Usage: ${disk_usage}%"

if [ "$disk_usage" -ge 85 ]; then
    log_message "CRITICAL: Root disk usage is high"
    disk_status="CRITICAL"
elif [ "$disk_usage" -ge 70 ]; then
    log_message "WARNING: Root disk usage is increasing"
    disk_status="WARNING"
else
    disk_status="NORMAL"
fi

echo "Disk Status    : $disk_status"

echo "----------------------------------"
echo "SSH SERVICE STATUS"

if systemctl is-active --quiet sshd; then
    echo "SSH Service    : RUNNING"
    ssh_status="RUNNING"
else
    echo "SSH Service    : NOT RUNNING"
    ssh_status="NOT RUNNING"
fi

echo "----------------------------------"

if [ "$disk_status" = "CRITICAL" ] || [ "$ssh_status" = "NOT RUNNING" ]; then
    overall_status="CRITICAL"
elif [ "$disk_status" = "WARNING" ]; then
    overall_status="WARNING"
else
    overall_status="HEALTHY"
fi

echo "Overall Status : $overall_status"

log_message "Health check completed: $overall_status"

echo "=================================="
echo "          CHECK COMPLETED"
echo "=================================="
```

### Step 3: Give execute permission

```bash
chmod +x health_check.sh
```

### Step 4: Execute the script

```bash
./health_check.sh
```

### Step 5: Review logs

```bash
cat health.log
```

### Step 6: Validate and debug

```bash
bash -n health_check.sh
bash -x health_check.sh
```

**Expected learning outcome:**

The script displays server information, CPU load, memory details, root disk usage and SSH service status. It also records monitoring activity in a log file and reports an overall health status.

Note: This is a beginner-level monitoring project. CPU and memory are displayed but do not yet have threshold-based alerts.

## 16. Real-World DevOps Applications

| Bash Concept | Real-World Application |
|---|---|
| Variables | Store server details and paths |
| Arguments | Pass environment or backup locations |
| Conditions | Check disk and service status |
| Loops | Process multiple servers and files |
| Functions | Reuse automation logic |
| Arrays | Manage multiple service names |
| Exit Codes | Detect command failures |
| Logging | Maintain execution records |
| Cron | Schedule automated tasks |
| Debugging | Troubleshoot script failures |

### Practical Linux Administration Examples

Bash scripting can help automate:

- Daily server health reports.
- Filesystem utilization checks.
- Service availability checks.
- Log file cleanup.
- Backup verification.
- User account checks.
- Package update reporting.


## 17. Key Takeaways

- Bash scripting is essential for Linux automation.
- Variables and arguments make scripts flexible.
- Conditions and loops help automate repetitive operations.
- Functions and arrays improve script organization.
- Exit codes help detect command failures.
- Logging and debugging make scripts easier to maintain.
- Cron automates scheduled tasks.
- Server health monitoring is a practical application of Bash scripting.

## 18. Conclusion

Day 23 helped me strengthen my Bash scripting knowledge through structured scripts and practical Linux administration examples.

I learned how to combine Linux commands, conditions, loops, functions, logging and error handling to build reusable automation scripts.

My next step is to apply these scripting concepts to more advanced DevOps workflows and automation practices.

**Continuing my 77-Day DevOps Learning Journey! 🚀**

#77DaysOfDevOps #Day23 #BashScripting #Linux #DevOps #Automation #ShellScripting #LinuxAdministration #CloudComputing #LearningJourney
