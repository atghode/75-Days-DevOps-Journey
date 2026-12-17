# Day 28 - Jenkins Jobs, Plugins and Maven

## 1. Overview

As part of my 77 Days of DevOps learning challenge, Day 28 focused on Jenkins Jobs, Plugins, Build Triggers, and Apache Maven.

The objective was to understand how Jenkins automates software build processes and how Maven helps compile, test, package, and manage Java applications.

## 2. Learning Objectives

- Understand different Jenkins job types.
- Learn about Jenkins plugins and plugin management.
- Understand Jenkins build triggers.
- Learn Apache Maven fundamentals.
- Understand Maven project structure and `pom.xml`.
- Practise Maven build lifecycle commands.
- Integrate Jenkins with Maven.
- Create and execute Jenkins Freestyle jobs.

## 3. Jenkins Jobs

A Jenkins Job is a task configured in Jenkins to automate activities such as building, testing, and deploying applications.

### Types of Jenkins Jobs

**1. Freestyle Project**
- Configured through the Jenkins web interface.
- Supports source code management.
- Allows shell commands and build steps.
- Useful for simple automation tasks.

**2. Pipeline Job**
- Defines the CI/CD workflow as code.
- Uses a Jenkinsfile.
- Supports multiple stages such as Build, Test, and Deploy.

**3. Multibranch Pipeline**
- Automatically discovers branches in a Git repository.
- Executes a separate pipeline for each branch containing a Jenkinsfile.

## 4. Jenkins Plugins

Plugins extend Jenkins functionality and allow integration with external tools.

Some commonly used plugins:

| Plugin | Purpose |
|---|---|
| Git Plugin | Connect Jenkins with Git repositories |
| GitHub Integration | Integrate Jenkins with GitHub |
| Pipeline Plugin | Create pipeline-based jobs |
| Maven Integration | Support Maven-related build workflows |
| Credentials Plugin | Securely manage credentials |

### Plugin Management

Navigation:

`Manage Jenkins → Plugins`

From this section, we can:
- Install plugins.
- Update existing plugins.
- Check installed plugins.
- Disable or uninstall plugins.

**Best Practice:** Install only the plugins required for your project and keep them updated.

## 5. Jenkins Build Triggers

Build triggers determine when Jenkins should execute a job.

| Trigger | Description |
|---|---|
| Build Now | Manually starts a build |
| Build Periodically | Runs a job at scheduled intervals |
| Poll SCM | Checks the repository for source code changes |
| GitHub Webhook | Starts a build when GitHub sends an event |
| Upstream Trigger | Starts a job after another job completes |

### Example: Poll SCM

```text
H/5 * * * *
```

This checks the source repository approximately every five minutes and triggers a build when changes are detected.

## 6. Introduction to Apache Maven

Apache Maven is a Java build automation and dependency management tool.

Maven helps developers:
- Compile Java source code.
- Run unit tests.
- Manage project dependencies.
- Package applications into JAR or WAR files.
- Maintain a standard project structure.

### How Jenkins and Maven Work Together

- Git stores the application source code.
- Jenkins automates the build process.
- Maven compiles, tests, and packages the application.
- Jenkins can then use the generated artifact in later pipeline stages.

## 7. Maven Project Structure

A standard Maven project follows this structure:

```text
day28-maven-demo/
│
├── pom.xml
│
└── src/
    ├── main/
    │   └── java/
    │       └── com/
    │           └── example/
    │               └── App.java
    │
    └── test/
        └── java/
```

### Important Files and Directories

- `pom.xml` – Maven project configuration file.
- `src/main/java` – Application source code.
- `src/test/java` – Test source code.
- `target/` – Generated build output and artifacts.

## 8. Understanding pom.xml

POM stands for Project Object Model.

It contains project information, dependencies, plugins, and build configuration.

Example:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>day28-maven-demo</artifactId>
    <version>1.0</version>
    <packaging>jar</packaging>

    <properties>
        <maven.compiler.release>21</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

</project>
```

### Important POM Elements

- `groupId` – Identifies the project group.
- `artifactId` – Identifies the application.
- `version` – Defines the project version.
- `packaging` – Defines the output type, such as JAR or WAR.
- `dependencies` – Lists required external libraries.
- `build` – Contains build configuration.

## 9. Maven Build Lifecycle

Maven uses a predefined build lifecycle.

| Command | Purpose |
|---|---|
| `mvn validate` | Validates the project |
| `mvn compile` | Compiles source code |
| `mvn test` | Runs unit tests |
| `mvn package` | Creates JAR or WAR |
| `mvn verify` | Performs verification checks |
| `mvn install` | Installs the artifact in the local Maven repository |
| `mvn deploy` | Publishes the artifact to a configured remote repository |
| `mvn clean` | Removes previous build output |

### Common Command

```bash
mvn clean package
```

This removes previous build output and creates a fresh application package.

## 10. Practical Lab – Install Maven on RHEL 9

### Step 1: Verify Java

```bash
java -version
```

### Step 2: Install Maven

```bash
sudo dnf install -y maven
```

### Step 3: Verify Maven

```bash
mvn -version
```

### Step 4: Check Maven Location

```bash
which mvn
```

### Step 5: Verify Maven as Jenkins User

```bash
sudo -u jenkins bash -lc 'mvn -version'
```

This confirms that the Jenkins service account can access Maven.

## 11. Create a Sample Maven Project

Create the project directory:

```bash
mkdir -p ~/day28-maven-demo/src/main/java/com/example

cd ~/day28-maven-demo
```

Create `App.java`:

```java
package com.example;

public class App {
    public static void main(String[] args) {
        System.out.println("Hello from Day 28!");
        System.out.println("Learning Jenkins and Maven.");
    }
}
```

Create the `pom.xml` file using the configuration shown earlier.

### Compile the Application

```bash
mvn compile
```

### Package the Application

```bash
mvn clean package
```

### Verify Generated JAR

```bash
ls -lh target/
```

### Execute the Application

```bash
java -cp target/day28-maven-demo-1.0.jar com.example.App
```

Expected output:

```text
Hello from Day 28!
Learning Jenkins and Maven.
```

## 12. Jenkins Freestyle Job – Linux System Check

Created a Freestyle project named:

`Day28-Linux-System-Check`

Configured an Execute Shell build step:

```bash
#!/bin/bash

echo "================================"
echo "Day 28 - Jenkins System Check"
echo "================================"

echo "Hostname:"
hostname

echo "Current Date:"
date

echo "System Uptime:"
uptime

echo "Memory Usage:"
free -h

echo "Disk Usage:"
df -h

echo "Java Version:"
java -version

echo "Maven Version:"
mvn -version

echo "System Check Completed"
```

Executed the job using **Build Now** and reviewed the Console Output.

## 13. Jenkins Freestyle Job – Maven Build

Created another Freestyle project:

`Day28-Maven-Build`

Configured the job to:
1. Create the Maven project structure.
2. Generate `App.java`.
3. Generate `pom.xml`.
4. Execute `mvn clean package`.
5. Verify the generated JAR file.

The generated artifact is available under the Jenkins workspace:

```text
/var/lib/jenkins/workspace/Day28-Maven-Build/day28-maven-demo/target/
```

## 14. Jenkins Build Results

| Build Status | Meaning |
|---|---|
| SUCCESS | Build completed successfully |
| FAILURE | Build failed |
| UNSTABLE | Build completed with test or other reported issues |
| ABORTED | Build was stopped |
| NOT_BUILT | Build was not executed |

## 15. Troubleshooting Commands

```bash
java -version
mvn -version
which java
which mvn
free -h
df -h
```

Important troubleshooting points:

- Check Java installation and version.
- Verify Maven installation.
- Check Maven availability for the Jenkins user.
- Review Jenkins Console Output.
- Verify `pom.xml` syntax and project structure.
- Check available memory and disk space.

## 16. Day 28 Practical Checklist

- [x] Understand Jenkins Freestyle Projects.
- [x] Understand Jenkins Pipeline Jobs.
- [x] Understand Multibranch Pipeline Jobs.
- [x] Explore Jenkins Dashboard and New Item.
- [x] Understand Jenkins plugins.
- [x] Explore Manage Jenkins → Plugins.
- [x] Check installed Jenkins plugins.
- [x] Understand Build Now trigger.
- [x] Understand Build Periodically trigger.
- [x] Understand Poll SCM trigger.
- [x] Understand GitHub Webhooks.
- [x] Understand Maven and its purpose.
- [x] Understand Maven project directory structure.
- [x] Understand pom.xml.
- [x] Understand Maven build lifecycle.
- [x] Verify Java 21 installation.
- [x] Install Maven using DNF.
- [x] Verify Maven using `mvn -version`.
- [x] Check Maven executable location.
- [x] Create a Maven Java project.
- [x] Create App.java.
- [x] Create pom.xml.
- [x] Run `mvn compile`.
- [x] Run `mvn clean package`.
- [x] Verify generated JAR file.
- [x] Execute Java application.
- [x] Verify Maven access as Jenkins service user.
- [x] Create Day28-Linux-System-Check Freestyle job.
- [x] Execute Linux System Check job and inspect Console Output.
- [x] Create Day28-Maven-Build Freestyle job.
- [x] Build Java application using Jenkins and Maven.
- [x] Inspect generated artifact in Jenkins workspace.
- [x] Understand Git repository integration with Jenkins.
- [x] Understand Jenkins build results and troubleshooting.
- [x] Document Day 28 learning in README.md.

## 17. Key Takeaways

- Jenkins Jobs automate software development activities.
- Plugins extend Jenkins functionality.
- Build triggers control when jobs execute.
- Maven automates Java builds and dependency management.
- `pom.xml` defines Maven project configuration.
- Jenkins can execute Maven commands to build Java applications.
- The generated JAR file can be used in subsequent CI/CD stages.

## 18. Conclusion

Day 28 helped me understand Jenkins job types, plugin management, build triggers, and Maven fundamentals.

I also practised installing Maven on RHEL 9, creating a Java application, generating a JAR file, and executing Maven builds through Jenkins Freestyle projects.

This hands-on practice strengthened my understanding of CI automation and Java build processes.

**Next Topic: Day 29 – Jenkins Pipeline and Jenkinsfile**

#77DaysOfDevOps #DevOps #Jenkins #ApacheMaven #Linux #RHEL9 #CICD #Automation #Java #LearningJourney
