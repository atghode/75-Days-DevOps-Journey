# Day 22 - Python for DevOps

## 1. Overview

Python is one of the most widely used programming languages in DevOps. It helps engineers automate repetitive tasks, manage infrastructure, monitor systems, interact with cloud platforms, and simplify operational activities.

On Day 22 of my 77 Days of DevOps learning journey, I started learning Python programming from the fundamentals and explored its practical applications in DevOps.

Today's focus was on Python basics, programming concepts, system automation, file handling, API communication, AWS automation using Boto3, and building a basic server health monitoring script.

## 2. Learning Objectives

- Understand Python and its importance in DevOps.
- Understand Python installation and environment setup.
- Learn variables and data types.
- Understand operators and conditional statements.
- Practice loops and functions.
- Learn Python modules and libraries.
- Understand exception handling.
- Perform file operations using Python.
- Execute Linux commands using Python.
- Understand REST API communication.
- Learn AWS automation using Boto3.
- Understand Python virtual environments.
- Build a basic server health monitoring script.

## 3. Introduction to Python

Python is a high-level, general-purpose programming language known for its simple syntax and readability.

### Why Python is used in DevOps

- Linux server administration and automation.
- Cloud infrastructure management.
- Monitoring and reporting.
- CI/CD automation.
- API integration.
- Application deployment.
- Configuration management.
- Infrastructure automation.

### Example: First Python Program

```python
print("Hello, DevOps!")
print("Welcome to Python Programming")
print("Learning Python for Automation")
```

**Output:**

```text
Hello, DevOps!
Welcome to Python Programming
Learning Python for Automation
```

## 4. Python Installation and Environment Setup

Verified Python installation and package management using Windows PowerShell and VS Code.

### Check Python version

```powershell
python --version
```

### Check pip version

```powershell
python -m pip --version
```

### Check Python installation location

```powershell
where.exe python
```

### Install a Python package

```powershell
python -m pip install requests
```

**Important tools:**

| Tool | Purpose |
|---|---|
| Python | Programming and automation |
| VS Code | Code editor |
| PowerShell | Windows command execution |
| RHEL 9 VM | Linux-based Python practice |
| pip | Python package installation |

## 5. Python Variables

Variables are used to store information that can be accessed and modified during program execution.

### Example

```python
server_name = "Web-Server-01"
server_ip = "192.168.1.10"
cpu_usage = 75
memory_usage = 68
disk_usage = 82

print(server_name)
print(server_ip)
print(cpu_usage)
print(memory_usage)
print(disk_usage)
```

### DevOps applications

Variables can store:

- Server names and IP addresses.
- CPU and memory utilization.
- Disk utilization.
- Cloud resource details.
- Application status.
- Deployment information.

## 6. Python Data Types

Data types define the kind of information stored in a variable.

| Data Type | Description | Example |
|---|---|---|
| `str` | Text | `"Linux"` |
| `int` | Whole number | `100` |
| `float` | Decimal number | `75.5` |
| `bool` | True or False | `True` |
| `list` | Ordered, changeable collection | `["EC2", "S3"]` |
| `tuple` | Ordered, immutable collection | `("RHEL", "Ubuntu")` |
| `dict` | Key-value pairs | `{"cpu": 75}` |
| `set` | Unique values | `{"Linux", "AWS"}` |

### Example: List

```python
servers = ["Web01", "Web02", "DB01"]

print(servers)
print(servers[0])

servers.append("App01")

print(servers)
```

### Example: Dictionary

```python
server = {
    "name": "Web01",
    "ip": "192.168.1.10",
    "os": "RHEL",
    "status": "Running"
}

print(server["name"])
print(server["ip"])
print(server["status"])
```

### Check data types

```python
server_name = "Web01"
server_count = 10
cpu_usage = 75.5
service_running = True

print(type(server_name))
print(type(server_count))
print(type(cpu_usage))
print(type(service_running))
```

## 7. Python Operators

Operators perform mathematical calculations, comparisons, and logical operations.

### Arithmetic operators

| Operator | Description |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `%` | Modulus |
| `**` | Power |
| `//` | Floor division |

### Comparison operators

| Operator | Description |
|---|---|
| `==` | Equal to |
| `!=` | Not equal to |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |

### Logical operators

- `and` – Both conditions must be true.
- `or` – At least one condition must be true.
- `not` – Reverses the Boolean result.

### Example

```python
cpu_usage = 85
memory_usage = 90

if cpu_usage > 80 and memory_usage > 80:
    print("High resource utilization detected")
```

## 8. Conditional Statements – if, elif and else

Conditional statements allow Python to make decisions based on specific conditions.

### Example: Disk monitoring

```python
disk_usage = 85

if disk_usage > 80:
    print("CRITICAL: Disk usage is high")

elif disk_usage >= 70:
    print("WARNING: Disk usage is increasing")

else:
    print("OK: Disk usage is normal")
```

### DevOps applications

- Check service availability.
- Identify high disk utilization.
- Validate deployment status.
- Check server health.
- Generate alerts based on thresholds.

## 9. Python Loops – for and while

Loops allow a program to execute instructions repeatedly.

### For loop

A `for` loop is useful for processing collections such as server lists.

```python
servers = ["Web01", "Web02", "DB01", "App01"]

for server in servers:
    print(server)
```

### While loop

A `while` loop continues executing as long as its condition is true.

```python
count = 1

while count <= 5:
    print("Checking server", count)
    count = count + 1
```

### DevOps applications

- Process multiple servers.
- Check multiple services.
- Collect monitoring information.
- Automate repetitive tasks.

## 10. Python Functions

Functions are reusable blocks of code designed to perform specific tasks.

### Basic function

```python
def check_server():
    print("Checking server health")
    print("Checking CPU")
    print("Checking Memory")
    print("Checking Disk")

check_server()
```

### Function with parameters

```python
def check_disk(server_name, disk_usage):

    print("Server:", server_name)
    print("Disk Usage:", disk_usage)

check_disk("Web01", 85)
check_disk("DB01", 65)
```

### Function with return

```python
def calculate_total(cpu, memory):
    return cpu + memory

result = calculate_total(60, 70)

print(result)
```

**Key takeaway:** Functions improve code reusability, readability, and maintainability.

## 11. Python Modules and Libraries

Modules and libraries provide reusable functionality that helps developers avoid writing everything from scratch.

### Important modules and libraries for DevOps

| Module / Library | Purpose |
|---|---|
| `os` | Operating system interaction |
| `platform` | System and OS information |
| `datetime` | Date and time operations |
| `subprocess` | Execute external commands |
| `logging` | Record application events |
| `requests` | HTTP requests and API communication |
| `boto3` | AWS service automation |
| `psutil` | System resource monitoring |

### Example: OS module

```python
import os

print(os.name)
print(os.getcwd())
```

### Example: Platform module

```python
import platform

print(platform.system())
print(platform.release())
print(platform.version())
```

### Example: Datetime module

```python
import datetime

current_time = datetime.datetime.now()

print(current_time)
```

## 12. Executing Linux Commands Using subprocess

The `subprocess` module allows Python programs to execute external commands and interact with operating system utilities.

This is particularly useful for Linux System Administrators and DevOps Engineers.

### Example

```python
import subprocess

commands = [
    ["hostname"],
    ["uptime"],
    ["free", "-h"],
    ["df", "-h"]
]

for command in commands:

    print("\nExecuting:", " ".join(command))

    result = subprocess.run(
        command,
        capture_output=True,
        text=True
    )

    if result.returncode == 0:
        print(result.stdout)

    else:
        print(result.stderr)
```

### Important parameters

| Parameter | Purpose |
|---|---|
| `capture_output=True` | Captures command output |
| `text=True` | Returns output as readable text |
| `returncode` | Indicates command success or failure |
| `stdout` | Standard output |
| `stderr` | Error output |

### Linux commands used

| Command | Purpose |
|---|---|
| `hostname` | Display hostname |
| `uptime` | Display uptime and load average |
| `free -h` | Display memory utilization |
| `df -h` | Display filesystem utilization |

**Note:** Execute this Linux-specific example on the RHEL 9 VM.

## 13. Exception Handling – try and except

Exception handling allows Python programs to manage unexpected errors gracefully.

### Example

```python
try:
    number = int(input("Enter a number: "))
    print("Entered number:", number)

except ValueError:
    print("Please enter a valid number")
```

### File handling example

```python
try:
    with open("server.log", "r") as file:
        content = file.read()
        print(content)

except FileNotFoundError:
    print("Log file not found")
```

### DevOps applications

- Handle missing files.
- Manage API failures.
- Handle command execution errors.
- Identify unreachable servers.
- Validate configuration values.

## 14. Python File Handling

Python supports creating, reading, writing, and appending files.

This is useful when working with system logs, application logs, configuration files, and monitoring reports.

### Create and write a file

```python
with open("server_report.txt", "w") as file:

    file.write("Server Health Report\n")
    file.write("CPU Usage: 60%\n")
    file.write("Memory Usage: 70%\n")
    file.write("Disk Usage: 85%\n")

print("Report created successfully")
```

### Read a file

```python
with open("server_report.txt", "r") as file:

    content = file.read()

print(content)
```

### Append information

```python
with open("server_report.txt", "a") as file:

    file.write("Status: Warning\n")
```

### File modes

| Mode | Purpose |
|---|---|
| `r` | Read |
| `w` | Write or overwrite |
| `a` | Append |
| `x` | Create a new file |

## 15. Python and REST API Introduction

Python can communicate with external applications and services through APIs.

The Requests library makes HTTP communication easier.

### Install Requests

```powershell
python -m pip install requests
```

### Example: HTTP GET request

```python
import requests

response = requests.get(
    "https://www.google.com",
    timeout=10
)

print(response.status_code)
```

### Important HTTP status codes

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

**DevOps applications:** API health checks, cloud integrations, deployment automation, and monitoring.

## 16. AWS Automation Using Boto3

Boto3 is the AWS SDK for Python. It allows Python programs to communicate with AWS services.

### Install Boto3

```powershell
python -m pip install boto3
```

### Example: List S3 buckets

```python
import boto3

s3 = boto3.client("s3")

response = s3.list_buckets()

for bucket in response["Buckets"]:
    print(bucket["Name"])
```

### Example: List EC2 instances

```python
import boto3

ec2 = boto3.client(
    "ec2",
    region_name="ap-south-1"
)

response = ec2.describe_instances()

for reservation in response["Reservations"]:

    for instance in reservation["Instances"]:

        print("Instance ID:", instance["InstanceId"])
        print("Instance State:", instance["State"]["Name"])
        print("Instance Type:", instance["InstanceType"])
        print("-------------------------")
```

### Important Boto3 concepts

| Concept | Description |
|---|---|
| Client | Low-level access to AWS APIs |
| Resource | Higher-level object-oriented interface |
| Session | Manages AWS credentials and configuration |
| Region | AWS geographical area |
| Credentials | Authenticate AWS requests |

**Security best practices:**

- Never hardcode AWS access keys or secret keys.
- Use IAM roles or AWS CLI profiles.
- Apply least-privilege permissions.
- Avoid committing credentials to GitHub.
- Prefer read-only permissions when only retrieving information.

The examples above perform read-only AWS operations.

## 17. Python Virtual Environments

A virtual environment creates an isolated Python environment for an individual project.

It helps prevent dependency conflicts between projects.

### Create a virtual environment

```powershell
python -m venv venv
```

### Activate on Windows PowerShell

```powershell
.\venv\Scripts\Activate.ps1
```

### Install packages

```powershell
python -m pip install requests
```

### Check installed packages

```powershell
python -m pip list
```

### Deactivate

```powershell
deactivate
```

### Benefits

- Separate project dependencies.
- Avoid global package conflicts.
- Improve reproducibility.
- Simplify project management.
- Support cleaner development and deployment workflows.

## 18. Python Logging

Logging records events that occur during program execution.

It is important for debugging, monitoring, and troubleshooting automation scripts.

### Example

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

logging.info("Server health check started")
logging.warning("Disk usage is above 80 percent")
logging.error("Application service is not running")
```

### Logging levels

| Level | Purpose |
|---|---|
| DEBUG | Detailed debugging information |
| INFO | General execution information |
| WARNING | Potential problem |
| ERROR | Operation failed |
| CRITICAL | Serious failure |

## 19. Mini Project – Server Health Monitoring

### Project Objective

Build a basic Python script that collects Linux server information and checks CPU, memory, and disk utilization.

### Step 1: Install psutil

On RHEL 9, create a virtual environment and install the library:

```bash
python3 -m venv venv
source venv/bin/activate

python -m pip install psutil
```

### Step 2: Create server_health.py

```python
import platform
import psutil
import datetime

print("================================")
print("      SERVER HEALTH REPORT")
print("================================")

# System information
print("Hostname:", platform.node())
print("Operating System:", platform.system())
print("Date and Time:", datetime.datetime.now())

# CPU utilization
cpu_usage = psutil.cpu_percent(interval=1)

print("\nCPU Usage:", cpu_usage, "%")

# Memory utilization
memory = psutil.virtual_memory()

print("Memory Usage:", memory.percent, "%")

# Disk utilization
disk = psutil.disk_usage("/")

print("Disk Usage:", disk.percent, "%")

# Health status
if cpu_usage > 80 or memory.percent > 80 or disk.percent > 80:

    print("\nStatus: WARNING - High Resource Utilization")

else:

    print("\nStatus: HEALTHY - All Resources Normal")

print("================================")
```

### Step 3: Execute the script

```bash
python3 server_health.py
```

### Expected output

```text
================================
      SERVER HEALTH REPORT
================================
Hostname: rhel-server
Operating System: Linux

CPU Usage: 25.0 %
Memory Usage: 45.0 %
Disk Usage: 60.0 %

Status: HEALTHY - All Resources Normal
================================
```

Actual values depend on the system's resource utilization.

### Project concepts applied

- Python variables.
- Data types.
- Conditional statements.
- Modules and libraries.
- System information collection.
- CPU, memory, and disk monitoring.
- Basic automation logic.

### Possible improvements

- Add separate WARNING and CRITICAL thresholds.
- Save monitoring results to a file.
- Implement logging.
- Add exception handling.
- Schedule execution using Linux cron.
- Extend monitoring to multiple servers.

## 20. Practical Learning Checklist

- [ ] Verify Python installation and version.
- [ ] Verify pip installation.
- [ ] Create the Day 22 project folder.
- [ ] Open the project in VS Code.
- [ ] Create and execute hello.py.
- [ ] Practice variables and data types.
- [ ] Practice lists and dictionaries.
- [ ] Understand Python operators.
- [ ] Practice conditional statements.
- [ ] Practice for and while loops.
- [ ] Create reusable Python functions.
- [ ] Explore Python modules.
- [ ] Execute Linux commands using subprocess.
- [ ] Install and test Requests.
- [ ] Practice exception handling.
- [ ] Create, read, and append files.
- [ ] Create and activate a virtual environment.
- [ ] Understand AWS Boto3.
- [ ] Explore Python logging.
- [ ] Install and test psutil.
- [ ] Build the server health monitoring script.

## 21. Key Takeaways

1. Python is an important programming language for DevOps automation.
2. Variables and data types help organize information.
3. Conditions and loops help automate repetitive operations.
4. Functions make code reusable and maintainable.
5. Modules and libraries provide ready-to-use functionality.
6. The subprocess module allows Python to execute system commands.
7. Exception handling makes automation more reliable.
8. File handling is useful for logs and reports.
9. Boto3 enables AWS service automation using Python.
10. Virtual environments help manage project dependencies.
11. psutil can collect system resource utilization information.
12. Logging helps troubleshoot automation scripts.

## 22. Conclusion

Day 22 introduced Python programming fundamentals and their practical applications in DevOps.

I explored how Python can be used alongside Linux administration, system monitoring, API communication, and AWS automation.

The most important learning from today was understanding how programming concepts can be applied to real infrastructure and automation tasks.

This is an important step toward becoming a more automation-focused DevOps Engineer.

**Next Topic:** Day 23 – Bash Scripting: Structured DevOps Practice.

---

**Day 22/77 – Python for DevOps**

#77DaysOfDevOps #Python #PythonForDevOps #DevOps #Automation #Linux #AWS #Boto3 #SystemAdministration #CloudComputing #LearningInPublic #ContinuousLearning
