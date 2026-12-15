# Day 27 - Jenkins Architecture and Installation

## Overview

As part of my 77 Days of DevOps learning challenge, Day 27 focused on **Jenkins Architecture and Installation**.

Jenkins is an open-source automation server widely used in DevOps to automate software building, testing, and deployment processes. It plays an important role in implementing CI/CD workflows.

In this session, I learned the fundamentals of Jenkins, its architecture, prerequisites, installation on RHEL 9, and basic administration.

## Learning Objectives

- Understand Jenkins and its role in DevOps.
- Understand Continuous Integration and Continuous Delivery/Deployment.
- Learn Jenkins Controller-Agent architecture.
- Understand Executors and Jenkins Home directory.
- Learn Java prerequisites for Jenkins.
- Install Jenkins on RHEL 9.
- Access and configure the Jenkins web interface.
- Learn basic Jenkins service management and troubleshooting.

## 1. What is Jenkins?

Jenkins is an open-source automation server that helps automate repetitive software development tasks.

Common use cases include:

- Application build automation.
- Automated testing.
- Continuous Integration (CI).
- Continuous Delivery and Deployment (CD).
- Deployment automation.
- Scheduled tasks.
- Integration with DevOps tools.

## 2. Understanding CI/CD

### Continuous Integration (CI)

Continuous Integration is the practice of frequently integrating code changes into a shared repository and automatically building and testing the application.

Example workflow:

1. Developer pushes code to GitHub.
2. Jenkins detects the code change.
3. Jenkins downloads the latest source code.
4. Jenkins builds the application.
5. Jenkins runs automated tests.

### Continuous Delivery (CD)

Continuous Delivery automates the process of preparing tested software for release. Production deployment may require manual approval.

### Continuous Deployment

Continuous Deployment automatically deploys changes that successfully pass the required pipeline checks.

## 3. Jenkins Architecture

Jenkins commonly uses a Controller-Agent architecture.

### Jenkins Controller

The Controller is the central Jenkins server.

Responsibilities:

- Provides the Jenkins web interface.
- Manages users and permissions.
- Stores job and pipeline configurations.
- Schedules build jobs.
- Assigns tasks to agents.
- Tracks build results.
- Manages plugins and system configuration.

### Jenkins Agent

An Agent is a machine or execution environment that performs build tasks assigned by the Controller.

Examples:

- Linux Agent for Maven builds.
- Windows Agent for Windows application builds.
- Linux Agent for Docker builds.

### Jenkins Executor

An Executor is a slot that allows Jenkins to execute a build task.

For example, two available executors can allow two build tasks to run simultaneously, subject to available resources.

### Controller vs Agent

| Controller | Agent |
|---|---|
| Manages Jenkins | Executes assigned tasks |
| Schedules jobs | Runs build steps |
| Manages configuration | Provides execution environment |
| Coordinates agents | Reports build results |

## 4. Jenkins Home Directory

Jenkins stores important configuration and operational data in its Home directory.

Default location on our RHEL package installation:

```bash
/var/lib/jenkins
```

Important directories:

| Directory | Purpose |
|---|---|
| `/var/lib/jenkins/jobs` | Job configurations |
| `/var/lib/jenkins/plugins` | Installed plugins |
| `/var/lib/jenkins/secrets` | Sensitive Jenkins files |
| `/var/lib/jenkins/workspace` | Job workspaces |

The Jenkins Home directory should be protected and backed up regularly.

## 5. Java Prerequisite

Jenkins is a Java-based application and requires a supported Java runtime.

For this lab, Java 21 was selected.

Check Java:

```bash
java -version
```

Install Java 21 on RHEL 9:

```bash
sudo dnf install -y fontconfig java-21-openjdk
```

Verify:

```bash
java -version
which java
```

## 6. Jenkins LTS vs Weekly Releases

| LTS Release | Weekly Release |
|---|---|
| Stable release line | Frequent releases |
| Suitable for most production environments | New features arrive sooner |
| Longer release cycle | Weekly release cycle |

For this learning lab, we use Jenkins LTS.

## 7. Jenkins Installation on RHEL 9

### Step 1: Check system resources

```bash
free -h
df -h
nproc
```

### Step 2: Update system packages

```bash
sudo dnf update -y
```

### Step 3: Install wget

```bash
sudo dnf install -y wget
```

### Step 4: Add Jenkins LTS repository

```bash
sudo wget -O /etc/yum.repos.d/jenkins.repo \
https://pkg.jenkins.io/rpm-stable/jenkins.repo
```

### Step 5: Import Jenkins signing key

```bash
sudo rpm --import https://pkg.jenkins.io/rpm-stable/jenkins.io-2026.key
```

### Step 6: Refresh package metadata

```bash
sudo dnf makecache
```

### Step 7: Install Jenkins

```bash
sudo dnf install -y jenkins
```

### Step 8: Reload systemd

```bash
sudo systemctl daemon-reload
```

### Step 9: Enable Jenkins at boot

```bash
sudo systemctl enable jenkins
```

### Step 10: Start Jenkins

```bash
sudo systemctl start jenkins
```

### Step 11: Verify Jenkins service

```bash
sudo systemctl status jenkins
```

Expected service status:

```text
Active: active (running)
```

## 8. Jenkins Service Management

Important commands:

```bash
# Start Jenkins
sudo systemctl start jenkins

# Stop Jenkins
sudo systemctl stop jenkins

# Restart Jenkins
sudo systemctl restart jenkins

# Check Jenkins status
sudo systemctl status jenkins

# Enable Jenkins at boot
sudo systemctl enable jenkins

# Disable Jenkins at boot
sudo systemctl disable jenkins
```

## 9. Jenkins Default Port

Jenkins uses TCP port **8080** by default.

Check the listening port:

```bash
sudo ss -lntp | grep 8080
```

If firewall access is required for the lab:

```bash
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
```

Verify:

```bash
sudo firewall-cmd --list-ports
```

Security note: Do not expose an unsecured Jenkins interface directly to the public internet.

## 10. Accessing Jenkins Web Interface

Find the RHEL VM IP address:

```bash
hostname -I
```

Open Jenkins from the VM:

```text
http://localhost:8080
```

Or from the Windows host:

```text
http://YOUR-RHEL-VM-IP:8080
```

### Unlock Jenkins

Retrieve the initial administrator password:

```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

Copy the password into the Unlock Jenkins page.

### Install Plugins

For the beginner lab, select:

**Install suggested plugins**

Plugins extend Jenkins functionality and allow integration with other DevOps tools.

Examples:

- Git Plugin
- GitHub Plugin
- Pipeline Plugin
- Maven Integration Plugin
- Docker Plugin

### Create Administrator Account

Create the first administrator account with a username, strong password, full name, and email address.

After completing the setup, open the Jenkins Dashboard.

## 11. Jenkins Dashboard

Important dashboard sections:

| Section | Purpose |
|---|---|
| New Item | Create a Jenkins job |
| People | View Jenkins users |
| Build History | View previous builds |
| Manage Jenkins | Configure Jenkins |
| My Views | Organize jobs |
| Build Queue | View waiting jobs |
| Build Executor Status | View executor activity |

## 12. Jenkins Logs and Troubleshooting

Check the last 50 log entries:

```bash
sudo journalctl -u jenkins -n 50
```

Follow live logs:

```bash
sudo journalctl -u jenkins -f
```

Check memory:

```bash
free -h
```

Check CPU and processes:

```bash
top
```

Check disk space:

```bash
df -h
```

Check port 8080:

```bash
sudo ss -lntp | grep 8080
```

Check service status:

```bash
sudo systemctl status jenkins
```

Common issues:

| Problem | Possible reason |
|---|---|
| Jenkins fails to start | Java missing or unsupported |
| Browser cannot connect | Jenkins service stopped |
| Port 8080 unavailable | Port conflict or firewall |
| Plugin installation fails | Network or repository issue |
| Jenkins becomes slow | Insufficient RAM or CPU |

## 13. Jenkins Security Best Practices

- Use strong administrator passwords.
- Apply appropriate user permissions.
- Store credentials securely using Jenkins Credentials.
- Install only required plugins.
- Keep Jenkins and plugins updated.
- Restrict network access to the Jenkins interface.
- Use HTTPS for production access.
- Back up Jenkins Home regularly.

## 14. Practical Learning Checklist

- [ ] Check RHEL version and system resources.
- [ ] Check Java installation.
- [ ] Install Java 21 if required.
- [ ] Verify Java version.
- [ ] Install wget.
- [ ] Add Jenkins LTS repository.
- [ ] Import Jenkins signing key.
- [ ] Refresh package metadata.
- [ ] Install Jenkins.
- [ ] Reload systemd.
- [ ] Enable Jenkins at boot.
- [ ] Start Jenkins service.
- [ ] Verify Jenkins service status.
- [ ] Check port 8080.
- [ ] Configure firewall if required.
- [ ] Find the RHEL VM IP address.
- [ ] Open Jenkins in a browser.
- [ ] Retrieve initial administrator password.
- [ ] Unlock Jenkins.
- [ ] Install suggested plugins.
- [ ] Create administrator account.
- [ ] Explore Jenkins Dashboard.
- [ ] Explore Manage Jenkins.
- [ ] Check Jenkins logs using journalctl.
- [ ] Verify Jenkins Home directory.
- [ ] Verify Jenkins service account.
- [ ] Understand Controller-Agent architecture.
- [ ] Understand Executors and Jenkins port 8080.
- [ ] Document installation and verification commands in README.md.

## 15. Key Takeaways

Today I learned:

1. Jenkins is an open-source automation server.
2. Jenkins helps implement CI/CD workflows.
3. Jenkins uses Controller-Agent architecture.
4. Controller manages jobs and Agents execute assigned tasks.
5. Executors determine how many tasks can run concurrently.
6. Jenkins requires a supported Java runtime.
7. Jenkins uses port 8080 by default.
8. Jenkins Home stores important configuration and build data.
9. Jenkins services can be managed using systemctl.
10. Jenkins logs can be inspected using journalctl.

## Conclusion

Day 27 helped me understand the fundamentals of Jenkins, its architecture, and its installation on RHEL 9.

I am continuing to strengthen my practical DevOps skills through hands-on Linux and automation labs.

**Learning Progress: Day 27/77 – Jenkins Architecture and Installation**

#77DaysOfDevOps #Jenkins #DevOps #CICD #ContinuousIntegration #ContinuousDelivery #Linux #RHEL9 #Automation #LearningJourney
