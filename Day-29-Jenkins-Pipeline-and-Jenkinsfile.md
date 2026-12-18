# Day 29 - Jenkins Pipeline and Jenkinsfile

## 1. Overview

As part of my 77 Days of DevOps learning challenge, Day 29 focused on Jenkins Pipeline and Jenkinsfile.

The objective was to understand how to automate the complete CI/CD workflow using Pipeline as Code instead of configuring every build step manually through the Jenkins web interface.

I also explored Declarative and Scripted Pipelines, Pipeline directives, Jenkins environment variables, Maven integration, and artifact archiving.

## 2. Learning Objectives

- Understand Jenkins Pipeline and its purpose.
- Understand Pipeline as Code.
- Learn about Jenkinsfile.
- Understand Declarative and Scripted Pipelines.
- Learn Pipeline structure and syntax.
- Understand stages, steps, and agents.
- Learn environment variables and parameters.
- Understand Jenkins Pipeline post conditions.
- Create a Maven CI Pipeline.
- Build and package a Java application using Jenkins.
- Archive generated artifacts.
- Understand GitHub integration with Jenkins Pipelines.
- Learn basic Pipeline troubleshooting.

## 3. What is Jenkins Pipeline?

Jenkins Pipeline is a suite of plugins that supports implementing and integrating continuous delivery pipelines into Jenkins.

A Pipeline automates different stages of the software delivery process.

Typical CI/CD workflow:

```text
Developer
    |
    v
GitHub Repository
    |
    v
Jenkins Pipeline
    |
    v
Source Code Checkout
    |
    v
Build
    |
    v
Test
    |
    v
Package
    |
    v
Deploy
    |
    v
Application Delivery
```

### Benefits of Jenkins Pipeline

- Automates software build and delivery processes.
- Reduces manual intervention.
- Supports complex CI/CD workflows.
- Provides visibility into build stages.
- Supports integration with Git and other DevOps tools.
- Allows Pipeline configuration to be maintained as code.

## 4. What is Jenkinsfile?

A Jenkinsfile is a text file containing the definition of a Jenkins Pipeline.

It defines:
- What tasks Jenkins should execute.
- The order in which tasks should execute.
- Which agent should execute the Pipeline.
- Which commands should run.
- What happens when a build succeeds or fails.

The standard filename is:

```text
Jenkinsfile
```

Example project structure:

```text
java-application/
│
├── Jenkinsfile
├── pom.xml
├── README.md
│
└── src/
    ├── main/
    │   └── java/
    └── test/
        └── java/
```

### Advantages of Jenkinsfile

- Pipeline configuration can be stored in Git.
- Changes can be tracked through version control.
- Team members can review Pipeline changes.
- Previous configurations can be restored.
- Pipeline configuration stays with the application code.

This approach is called **Pipeline as Code**.

## 5. Declarative Pipeline vs Scripted Pipeline

Jenkins supports two major Pipeline syntax styles.

### Declarative Pipeline

- Uses a structured syntax.
- Easier for beginners to understand.
- Uses predefined sections such as `pipeline`, `agent`, `stages`, and `steps`.
- Recommended for standard CI/CD workflows.

Example:

```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building application'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application'
            }
        }
    }
}
```

### Scripted Pipeline

- Based on Groovy scripting.
- Provides greater programming flexibility.
- Useful for advanced Pipeline logic.
- Requires knowledge of Groovy and Jenkins Pipeline APIs.

Example:

```groovy
node {
    stage('Build') {
        echo 'Building application'
    }

    stage('Test') {
        echo 'Testing application'
    }

    stage('Deploy') {
        echo 'Deploying application'
    }
}
```

### Comparison

| Declarative Pipeline | Scripted Pipeline |
|---|---|
| Structured syntax | Groovy-based scripting |
| Easier to learn | More programming flexibility |
| Uses predefined sections | Uses Groovy programming constructs |
| Suitable for standard workflows | Useful for complex workflows |

## 6. Jenkins Pipeline Structure

Understanding the main Pipeline keywords is important.

### pipeline

Defines the entire Declarative Pipeline.

```groovy
pipeline {
}
```

### agent

Specifies where the Pipeline or stage should execute.

```groovy
agent any
```

Other options include:

```groovy
agent none
```

A label-based agent can be specified as:

```groovy
agent {
    label 'linux'
}
```

### stages

Contains the different stages of the Pipeline.

```groovy
stages {
}
```

### stage

Represents one logical phase of the Pipeline.

```groovy
stage('Build') {
}
```

### steps

Contains the commands executed within a stage.

```groovy
steps {
    echo 'Starting build'
    sh 'hostname'
}
```

### Pipeline hierarchy

```text
pipeline
│
├── agent
│
└── stages
    │
    ├── stage('Build')
    │   └── steps
    │
    ├── stage('Test')
    │   └── steps
    │
    └── stage('Deploy')
        └── steps
```

## 7. Jenkins Pipeline Directives

### 7.1 Environment

Defines environment variables used by the Pipeline.

Example:

```groovy
pipeline {
    agent any

    environment {
        APP_NAME = 'day29-demo'
        ENVIRONMENT = 'development'
    }

    stages {
        stage('Display Information') {
            steps {
                echo "Application: ${APP_NAME}"
                echo "Environment: ${ENVIRONMENT}"
            }
        }
    }
}
```

Environment variables help maintain reusable configuration values.

Never hardcode passwords or access tokens in a Jenkinsfile.

### 7.2 Parameters

Parameters allow users to provide input before starting a Pipeline.

Example:

```groovy
pipeline {
    agent any

    parameters {
        choice(
            name: 'ENVIRONMENT',
            choices: ['development', 'testing', 'production'],
            description: 'Select deployment environment'
        )
    }

    stages {
        stage('Show Environment') {
            steps {
                echo "Selected environment: ${params.ENVIRONMENT}"
            }
        }
    }
}
```

### 7.3 Post

The `post` directive defines actions after Pipeline execution.

Example:

```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building application'
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution finished'
        }

        success {
            echo 'Pipeline completed successfully'
        }

        failure {
            echo 'Pipeline failed'
        }
    }
}
```

Common post conditions:

| Condition | Purpose |
|---|---|
| always | Executes regardless of result |
| success | Executes when Pipeline succeeds |
| failure | Executes when Pipeline fails |
| unstable | Executes when Pipeline is unstable |
| aborted | Executes when Pipeline is aborted |
| changed | Executes when the result changes from the previous build |

### 7.4 When

Controls whether a stage should execute.

Example:

```groovy
stage('Deploy to Production') {
    when {
        branch 'main'
    }

    steps {
        echo 'Production deployment stage'
    }
}
```

This example is intended for a branch-aware Pipeline, such as a Multibranch Pipeline.

### 7.5 Tools

Specifies configured tools such as Maven or JDK installations.

Example:

```groovy
pipeline {
    agent any

    tools {
        maven 'Maven-3'
    }

    stages {
        stage('Build') {
            steps {
                sh 'mvn -version'
            }
        }
    }
}
```

The tool name must match the Maven installation configured under:

`Manage Jenkins → Tools`

## 8. Important Jenkins Pipeline Commands

| Command | Purpose |
|---|---|
| `echo` | Prints messages |
| `sh` | Executes Linux shell commands |
| `checkout scm` | Checks out the configured source repository |
| `git` | Performs Git checkout using Pipeline syntax |
| `readFile` | Reads file contents |
| `writeFile` | Creates or writes a file |
| `archiveArtifacts` | Archives build artifacts |
| `junit` | Publishes JUnit test results |
| `error` | Stops the Pipeline with an error |

Example:

```groovy
steps {
    echo 'Checking Java version'
    sh 'java -version'

    echo 'Checking Maven version'
    sh 'mvn -version'
}
```

### Difference between sh and bat

- `sh` – Used for Linux and Unix commands.
- `bat` – Used for Windows batch commands.

For my RHEL 9 Jenkins environment, I use `sh`.

## 9. Jenkins Workspace

A Jenkins workspace is a directory where Jenkins checks out source code and executes build commands.

Default workspace location:

```text
/var/lib/jenkins/workspace/
```

Example:

```text
/var/lib/jenkins/workspace/Day29-Maven-CI-Pipeline/
```

### Important Jenkins Environment Variables

| Variable | Meaning |
|---|---|
| `WORKSPACE` | Current job workspace |
| `BUILD_NUMBER` | Current build number |
| `BUILD_ID` | Current build identifier |
| `JOB_NAME` | Current job name |
| `JENKINS_URL` | Jenkins server URL, if configured |
| `NODE_NAME` | Name of the agent running the build |

Example:

```groovy
steps {
    echo "Job Name: ${JOB_NAME}"
    echo "Build Number: ${BUILD_NUMBER}"
    echo "Workspace: ${WORKSPACE}"

    sh 'pwd'
    sh 'ls -la'
}
```

## 10. First Jenkins Pipeline – Hello World

Created a Jenkins Pipeline job:

```text
Day29-Hello-Pipeline
```

Configured the following Jenkinsfile:

```groovy
pipeline {
    agent any

    stages {
        stage('Hello') {
            steps {
                echo 'Hello from Day 29!'
                echo 'Learning Jenkins Pipeline.'
                sh 'hostname'
                sh 'date'
            }
        }
    }
}
```

### Execution Steps

1. Open Jenkins Dashboard.
2. Click New Item.
3. Enter `Day29-Hello-Pipeline`.
4. Select Pipeline.
5. Configure Pipeline script.
6. Paste the Jenkinsfile.
7. Save the job.
8. Click Build Now.
9. Review Console Output.

Expected output:

```text
Hello from Day 29!
Learning Jenkins Pipeline.
```

## 11. Complete CI Pipeline – Maven Build and Test

Created a Maven CI Pipeline that performs:

1. Project preparation.
2. Java compilation.
3. Maven test execution.
4. Application packaging.
5. Artifact archiving.

### Complete Jenkinsfile

```groovy
pipeline {
    agent any

    environment {
        APP_NAME = 'day29-maven-demo'
    }

    stages {

        stage('Checkout / Prepare') {
            steps {
                echo 'Preparing Maven project'

                sh '''
                    mkdir -p ${APP_NAME}/src/main/java/com/example
                    mkdir -p ${APP_NAME}/src/test/java/com/example

                    cat > ${APP_NAME}/src/main/java/com/example/App.java <<'EOF'
package com.example;

public class App {
    public static void main(String[] args) {
        System.out.println("Hello from Day 29 Jenkins Pipeline!");
    }
}
EOF

                    cat > ${APP_NAME}/pom.xml <<'EOF'
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>day29-maven-demo</artifactId>
    <version>1.0</version>
    <packaging>jar</packaging>

    <properties>
        <maven.compiler.release>21</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>
</project>
EOF
                '''
            }
        }

        stage('Build') {
            steps {
                echo 'Compiling Java application'

                dir("${APP_NAME}") {
                    sh 'mvn compile'
                }
            }
        }

        stage('Test') {
            steps {
                echo 'Running Maven tests'

                dir("${APP_NAME}") {
                    sh 'mvn test'
                }
            }
        }

        stage('Package') {
            steps {
                echo 'Packaging Java application'

                dir("${APP_NAME}") {
                    sh 'mvn package'
                    sh 'ls -lh target/'
                }
            }
        }

        stage('Archive Artifact') {
            steps {
                archiveArtifacts artifacts: "${APP_NAME}/target/*.jar",
                                 fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'CI Pipeline completed successfully!'
        }

        failure {
            echo 'CI Pipeline failed. Check Console Output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
```

### Pipeline Stage Explanation

| Stage | Activity |
|---|---|
| Checkout / Prepare | Creates Java source and Maven configuration |
| Build | Compiles Java source code |
| Test | Executes Maven test phase |
| Package | Creates JAR file |
| Archive Artifact | Saves generated JAR in Jenkins |

Note: This introductory project does not contain test classes. Maven may report that there are no tests to run. This is expected.

### Expected Artifact

```text
day29-maven-demo/target/day29-maven-demo-1.0.jar
```

## 12. Archive Build Artifacts

Jenkins can archive files generated during a build.

Example:

```groovy
archiveArtifacts artifacts: 'target/*.jar',
                 fingerprint: true
```

Benefits:
- Stores generated build files.
- Makes artifacts available from the Jenkins build page.
- Helps track build outputs.
- Supports artifact verification and later delivery stages.

## 13. Pipeline Script vs Pipeline Script from SCM

Jenkins provides two common ways to configure a Pipeline.

### Pipeline Script

- Jenkinsfile is entered directly into the Jenkins web interface.
- Useful for learning and testing.
- Changes are maintained in Jenkins job configuration.

### Pipeline Script from SCM

- Jenkins retrieves the Jenkinsfile from a Git repository.
- Pipeline configuration is maintained in version control.
- Supports team collaboration and change tracking.

### GitHub Integration Steps

1. Create a GitHub repository.
2. Add Jenkinsfile to the repository.
3. Open the Jenkins Pipeline job.
4. Select Configure.
5. Choose Pipeline script from SCM.
6. Select Git.
7. Enter the repository URL.
8. Configure credentials if required.
9. Select the correct branch.
10. Set Script Path to `Jenkinsfile`.
11. Save and execute the job.

For private repositories, use Jenkins Credentials instead of hardcoding usernames and passwords.

## 14. GitHub Webhook Integration

A GitHub Webhook allows GitHub to notify Jenkins when an event occurs, such as a code push.

Typical workflow:

```text
Developer pushes code
        |
        v
GitHub Repository
        |
        v
GitHub Webhook
        |
        v
Jenkins
        |
        v
Pipeline Execution
        |
        v
Build and Test
```

Important requirements:
- Jenkins must be reachable from GitHub.
- The correct Jenkins integration and trigger must be configured.
- Webhook configuration must be correct.
- Secure webhook configuration should be used.

A Jenkins server running only inside a local VM network is not normally reachable directly from GitHub.

## 15. Jenkins Pipeline Troubleshooting

Common errors and solutions:

| Error | Possible Cause | Troubleshooting |
|---|---|---|
| `mvn: command not found` | Maven unavailable to Jenkins | Check Maven installation and PATH |
| `JAVA_HOME is not defined correctly` | Incorrect Java environment | Verify Java and JAVA_HOME |
| `Permission denied` | File permissions issue | Check Jenkins user permissions |
| `Compilation failure` | Java source or compiler issue | Review Maven output |
| Repository connection failure | Network or Git configuration | Verify URL, DNS and credentials |
| `No such DSL method` | Missing plugin or unsupported Pipeline step | Check plugin installation and syntax |

### Useful Linux Commands

```bash
# Verify Java
java -version

# Verify Maven
mvn -version

# Check Maven location
which mvn

# Check Jenkins service
sudo systemctl status jenkins

# Check Jenkins logs
sudo journalctl -u jenkins -n 100

# Check memory
free -h

# Check disk
df -h

# Check Jenkins process
ps -ef | grep jenkins
```

### Troubleshooting Approach

1. Open the failed Jenkins build.
2. Select Console Output.
3. Identify the first meaningful error.
4. Find the stage that failed.
5. Check the command that failed.
6. Verify Java, Maven, permissions and network connectivity.
7. Fix the issue and execute the Pipeline again.

## 16. Jenkins Pipeline Best Practices

1. Store Jenkinsfiles in Git.
2. Use meaningful stage names.
3. Keep Pipelines simple and readable.
4. Use Jenkins Credentials for secrets.
5. Never hardcode passwords or access tokens.
6. Separate Build, Test, Package and Deploy stages.
7. Archive important build artifacts.
8. Use proper error handling.
9. Avoid unnecessary plugins.
10. Use separate development, testing and production environments.
11. Add approval steps before sensitive production deployments.
12. Keep Jenkins and plugins updated.

## 17. Day 29 Practical Assignment Checklist

- [x] Understand Jenkins Pipeline and its purpose.
- [x] Understand the difference between Freestyle Job and Pipeline Job.
- [x] Understand Jenkinsfile and Pipeline as Code.
- [x] Understand Declarative Pipeline.
- [x] Understand Scripted Pipeline.
- [x] Understand pipeline, agent, stages, stage and steps.
- [x] Understand the purpose of agent any.
- [x] Understand the environment directive.
- [x] Understand the parameters directive.
- [x] Understand the post directive.
- [x] Understand the when directive.
- [x] Understand the tools directive.
- [x] Learn echo and sh commands.
- [x] Understand Jenkins workspace.
- [x] Learn important Jenkins environment variables.
- [x] Create a Day29-Hello-Pipeline job.
- [x] Write the first Hello World Jenkinsfile.
- [x] Execute the Hello World Pipeline.
- [x] Inspect Pipeline Console Output.
- [x] Understand Build, Test, Package and Deploy stages.
- [x] Create the Day29-Maven-CI-Pipeline job.
- [x] Write the complete Maven CI Pipeline.
- [x] Create the Java project through the Pipeline.
- [x] Execute the Maven compile stage.
- [x] Execute the Maven test stage.
- [x] Execute the Maven package stage.
- [x] Verify the generated JAR artifact.
- [x] Archive the JAR using archiveArtifacts.
- [x] Understand Pipeline script configuration.
- [x] Understand Pipeline script from SCM.
- [x] Understand Jenkinsfile integration with GitHub.
- [x] Understand GitHub Webhook integration.
- [x] Study Jenkins Pipeline failure scenarios.
- [x] Practise Pipeline troubleshooting commands.
- [x] Document Day 29 learning in README.md.

## 18. Key Takeaways

- Jenkins Pipeline automates the CI/CD workflow.
- Jenkinsfile defines the Pipeline as code.
- Declarative Pipeline provides a structured and readable approach.
- Scripted Pipeline provides greater Groovy flexibility.
- Agents define where Pipeline steps execute.
- Stages represent logical phases of the workflow.
- Steps contain the actual commands.
- Environment variables and parameters make Pipelines reusable.
- The `post` directive handles actions after execution.
- Maven can be integrated into Jenkins Pipelines to build Java applications.
- Jenkins can archive generated artifacts.
- GitHub integration allows Jenkinsfiles to be maintained in version control.

## 19. Conclusion

Day 29 helped me understand Jenkins Pipeline and Jenkinsfile, which are essential concepts in CI/CD automation.

I learned how to create Declarative and Scripted Pipelines, work with Pipeline directives, execute Linux and Maven commands, build Java applications, and archive generated artifacts.

This learning experience strengthened my understanding of Pipeline as Code and automated software build processes.

**Next Topic: Day 30 – Docker Architecture and Installation**

---

#77DaysOfDevOps #DevOps #Jenkins #JenkinsPipeline #Jenkinsfile #CICD #PipelineAsCode #Maven #Linux #RHEL9 #Automation #GitHub #ContinuousIntegration #LearningJourney
