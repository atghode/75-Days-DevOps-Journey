# Day 24 - Git and GitHub

## 1. Overview

Git and GitHub are essential tools in the DevOps ecosystem. They help engineers track code changes, maintain version history, collaborate with team members, and manage project files.

**Git** is a Distributed Version Control System (DVCS) that tracks changes in files and maintains project history.

**GitHub** is a cloud-based platform that hosts Git repositories and provides collaboration features.

In this lesson, we learned Git fundamentals, repository management, essential Git commands, and how to connect a local Git repository with GitHub.

## 2. Learning Objectives

By completing this lesson, I learned:

- Understand Version Control Systems.
- Understand Git and GitHub.
- Identify the differences between Git and GitHub.
- Understand the Git workflow.
- Install and verify Git.
- Configure Git username and email.
- Initialize and manage local repositories.
- Stage and commit changes.
- View commit history and file differences.
- Create and use `.gitignore`.
- Create GitHub repositories.
- Connect local repositories to GitHub.
- Push and pull changes.
- Clone existing repositories.

## 3. What is Version Control?

Version Control is a system that tracks changes made to files over time.

It helps developers and DevOps engineers:

- Maintain project history.
- Track modifications.
- Identify who made changes.
- Restore previous versions.
- Collaborate with other team members.
- Manage application and infrastructure code.

### Types of Version Control Systems

| Type | Description |
|---|---|
| Local VCS | Tracks changes on one computer |
| Centralized VCS | Uses a central server |
| Distributed VCS | Each developer can maintain a complete repository history |

Git is a Distributed Version Control System.

## 4. What is Git?

Git is a free, open-source version control system created by Linus Torvalds in 2005.

It helps track changes in project files and maintain different versions of a project.

### Why is Git important in DevOps?

- Manage Bash and Python scripts.
- Track Terraform configurations.
- Maintain Ansible playbooks.
- Store Dockerfiles and Kubernetes YAML files.
- Support CI/CD automation.
- Collaborate with development and infrastructure teams.

## 5. What is GitHub?

GitHub is an online platform for hosting Git repositories and collaborating on projects.

It allows teams to:

- Store source code online.
- Share repositories.
- Review code changes.
- Manage issues and project tasks.
- Collaborate using pull requests.
- Integrate with CI/CD tools.

Official website: https://github.com

### Git vs GitHub

| Git | GitHub |
|---|---|
| Version control software | Online repository hosting platform |
| Installed locally | Accessed through the web and Git tools |
| Tracks changes and commits | Hosts Git repositories |
| Can work offline | Internet required for remote operations |
| Command-line tool | Web interface and collaboration features |

Other Git hosting platforms include GitLab and Bitbucket.

## 6. Understanding the Git Workflow

Git uses three important areas:

### 6.1 Working Directory

The folder where we create, modify, and delete project files.

Example:

```text
devops-project/
├── app.py
├── README.md
└── config.yaml
```

### 6.2 Staging Area

The staging area contains selected changes that will be included in the next commit.

Command:

```bash
git add README.md
```

### 6.3 Local Repository

The repository stores committed changes and project history.

Command:

```bash
git commit -m "Initial commit"
```

### Complete Git Workflow

```text
Working Directory
       |
       | git add
       v
Staging Area
       |
       | git commit
       v
Local Repository
       |
       | git push
       v
Remote GitHub Repository
```

## 7. Installing and Verifying Git

### Windows PowerShell

Verify Git installation:

```powershell
git --version
```

Check Git installation location:

```powershell
where.exe git
```

### RHEL 9 Linux

Verify Git:

```bash
git --version
```

Install Git if it is missing:

```bash
sudo dnf install git -y
```

Verify again:

```bash
git --version
```

Note: Git installed on Windows and Git installed inside a RHEL virtual machine are separate installations.

## 8. Configuring Git

Before creating commits, configure your identity.

### Configure username

```bash
git config --global user.name "Your Name"
```

### Configure email

```bash
git config --global user.email "your-email@example.com"
```

Use an email associated with your GitHub account if you want your commits linked to that account.

### Verify configuration

```bash
git config --global --list
```

### Git Configuration Levels

| Level | Description |
|---|---|
| System | Applies to all users on the computer |
| Global | Applies to the current user |
| Local | Applies only to the current repository |

Example of local configuration:

```bash
git config --local user.name "Project User"
```

Local configuration takes precedence over global configuration.

## 9. Creating the First Git Repository

Create a project directory:

```powershell
mkdir Day-24-Git-GitHub
cd Day-24-Git-GitHub
```

Create a README file:

```powershell
"# Day 24 - Git and GitHub" | Out-File -Encoding utf8 README.md
```

Initialize the repository:

```bash
git init
```

This creates a hidden `.git` directory that stores repository information and history.

Check repository status:

```bash
git status
```

Initially, README.md appears as an untracked file.

Stage the file:

```bash
git add README.md
```

Commit the changes:

```bash
git commit -m "Initial commit"
```

Congratulations! This creates the first commit in the local repository.

## 10. Important Git Commands

| Command | Purpose |
|---|---|
| `git init` | Initialize a new repository |
| `git status` | Check repository status |
| `git add filename` | Stage a specific file |
| `git add .` | Stage changes in the current directory |
| `git commit -m "message"` | Commit staged changes |
| `git log` | Display commit history |
| `git log --oneline` | Display compact commit history |
| `git diff` | Show unstaged changes |
| `git diff --staged` | Show staged changes |
| `git show` | Inspect a commit |
| `git config --list` | Display Git configuration |
| `git remote -v` | Display remote repositories |

### Practical Example

Modify README.md:

```powershell
Add-Content README.md "Learning Git fundamentals for DevOps."
```

Check status:

```bash
git status
```

Review changes:

```bash
git diff
```

Stage and commit:

```bash
git add README.md
git commit -m "Update README learning objectives"
```

View history:

```bash
git log --oneline
```

## 11. Understanding Git Commits

A commit is a recorded snapshot of staged project changes.

Each commit contains:

- Commit ID (hash).
- Author information.
- Date and time.
- Commit message.
- Recorded changes.

Example:

```text
a1b2c3d Update README learning objectives
e4f5g6h Initial commit
```

### Good Commit Message Examples

```text
Add server health check script
Fix database connection issue
Update Terraform variables
Add Dockerfile
Update Ansible playbook
```

Good commit messages make project history easier to understand and troubleshoot.

## 12. Understanding .gitignore

The `.gitignore` file specifies untracked files and patterns that Git should ignore.

It is useful for excluding:

- Temporary files.
- Log files.
- Environment files.
- Python cache files.
- Terraform local files.
- Other unnecessary files.

### Example .gitignore

```gitignore
# Python cache
__pycache__/
*.pyc

# Log files
*.log

# Environment files
.env
.env.*

# Temporary files
*.tmp

# Terraform local files
.terraform/
*.tfstate
*.tfstate.backup
```

**Important:** `.gitignore` does not automatically stop tracking a file that has already been committed. If a secret was committed, treat it as exposed and rotate it.

Never upload passwords, private keys, cloud access keys, or confidential information to GitHub.

## 13. Creating a GitHub Repository

Steps:

1. Open https://github.com
2. Sign in to your account.
3. Click the `+` icon.
4. Select New Repository.
5. Enter repository name: `Day-24-Git-GitHub`.
6. Add a description.
7. Choose Public or Private.
8. Leave README, `.gitignore`, and license initialization unchecked for this local-project exercise.
9. Click Create Repository.

GitHub creates an empty remote repository and displays its URL.

Example:

```text
https://github.com/YOUR-USERNAME/Day-24-Git-GitHub.git
```

Replace `YOUR-USERNAME` with your actual GitHub username.

## 14. Connecting Local Repository to GitHub

A local repository is stored on our computer.

A remote repository is hosted on a platform such as GitHub.

To connect the two, execute:

```bash
git remote add origin https://github.com/YOUR-USERNAME/Day-24-Git-GitHub.git
```

Verify the remote:

```bash
git remote -v
```

Expected output:

```text
origin  https://github.com/YOUR-USERNAME/Day-24-Git-GitHub.git (fetch)
origin  https://github.com/YOUR-USERNAME/Day-24-Git-GitHub.git (push)
```

### What is origin?

`origin` is the conventional nickname for the remote repository.

It makes it easier to refer to the GitHub repository in Git commands.

## 15. Pushing Code to GitHub

Push uploads local commits to the remote repository.

Set the branch name:

```bash
git branch -M main
```

Push the code:

```bash
git push -u origin main
```

### Understanding the command

| Part | Meaning |
|---|---|
| `git push` | Upload local commits |
| `-u` | Set upstream tracking |
| `origin` | Remote repository |
| `main` | Branch name |

After successful authentication and upload, refresh the GitHub repository page to verify the files.

For HTTPS authentication, GitHub supports methods such as Git Credential Manager and Personal Access Tokens. GitHub account passwords are not accepted for normal Git HTTPS operations.

Never share personal access tokens or private SSH keys.

## 16. Understanding git pull

Suppose another team member modifies a file directly on GitHub.

Your local repository may not contain that latest change.

Use:

```bash
git pull origin main
```

`git pull` generally performs two operations:

1. `git fetch` – Downloads remote changes.
2. `git merge` – Integrates those changes into the current branch.

It helps synchronize your local branch with the remote repository.

## 17. Understanding git clone

`git clone` downloads an existing remote repository to your computer.

Example:

```bash
git clone https://github.com/octocat/Hello-World.git
```

Navigate into the repository:

```bash
cd Hello-World
```

Check repository status:

```bash
git status
```

### Difference Between git init and git clone

| git init | git clone |
|---|---|
| Creates a new local repository | Copies an existing repository |
| Starts with local project files | Downloads files and Git history |
| Does not automatically connect to GitHub | Usually configures the remote automatically |

## 18. Complete Git and GitHub Daily Workflow

Example: Updating a Bash server-monitoring script.

```bash
# 1. Check repository status
git status

# 2. Review changes
git diff

# 3. Stage changes
git add server-monitor.sh

# 4. Commit changes
git commit -m "Update server monitoring script"

# 5. Upload changes to GitHub
git push
```

If the remote repository contains new changes, synchronize your branch appropriately:

```bash
git pull
```

This is a common workflow when working with a shared repository.

## 19. Git and GitHub in Real DevOps Projects

Git and GitHub are used with several DevOps tools.

| DevOps Tool | Git/GitHub Usage |
|---|---|
| Jenkins | Retrieves source code and runs CI/CD pipelines |
| Docker | Stores Dockerfiles and application code |
| Terraform | Tracks infrastructure configuration |
| Ansible | Stores playbooks and automation scripts |
| Kubernetes | Stores deployment YAML files |
| GitHub Actions | Automates workflows based on repository events |

### Real-world CI/CD example

```text
Developer
    |
    | Push Code
    v
GitHub Repository
    |
    | Repository Event
    v
Jenkins Pipeline
    |
    | Build and Test
    v
Docker Image
    |
    | Deployment
    v
Application Environment
```

This demonstrates why Git and GitHub are fundamental to modern DevOps workflows.

## 20. Common Git Errors and Troubleshooting

| Error | Possible Solution |
|---|---|
| `git is not recognized` | Verify Git installation and PATH |
| `Author identity unknown` | Configure username and email |
| `fatal: not a git repository` | Navigate to the correct repository |
| `remote origin already exists` | Check `git remote -v` and update the remote if needed |
| `rejected: fetch first` | Fetch and integrate remote changes before pushing |
| Authentication failed | Verify GitHub authentication |
| Files missing on GitHub | Check staging, commit, and push operations |

Useful troubleshooting commands:

```bash
git status
git log --oneline
git remote -v
git branch
git diff
```

## 21. Practical Learning Checklist

The following tasks are part of the Day 24 hands-on exercise:

- [ ] Verify Git installation using `git --version`.
- [ ] Configure global Git username.
- [ ] Configure global Git email.
- [ ] Verify Git configuration.
- [ ] Create the Day-24-Git-GitHub project directory.
- [ ] Create a README.md file.
- [ ] Initialize the repository using `git init`.
- [ ] Check repository status.
- [ ] Stage README.md using `git add`.
- [ ] Create the first commit.
- [ ] Modify README.md and review changes using `git diff`.
- [ ] Create a second commit.
- [ ] View commit history using `git log --oneline`.
- [ ] Create a `.gitignore` file.
- [ ] Add patterns for log files, `.env`, and temporary files.
- [ ] Create a GitHub repository named Day-24-Git-GitHub.
- [ ] Connect the local repository using `git remote add origin`.
- [ ] Verify the remote using `git remote -v`.
- [ ] Set the branch name to `main`.
- [ ] Push commits to GitHub.
- [ ] Verify uploaded files on GitHub.
- [ ] Make another local change, commit it, and push it.
- [ ] Clone the GitHub repository into a separate folder and verify it.

## 22. Key Takeaways

1. Git is a Distributed Version Control System.
2. GitHub is an online platform for hosting and collaborating on Git repositories.
3. Git tracks project changes and maintains commit history.
4. `git add` stages changes.
5. `git commit` records changes locally.
6. `git push` uploads commits to GitHub.
7. `git pull` downloads and integrates remote changes.
8. `git clone` copies an existing repository.
9. `.gitignore` excludes specified untracked files and patterns.
10. Git and GitHub are important for CI/CD and Infrastructure as Code.

## 23. Conclusion

Day 24 helped me understand the fundamentals of Git and GitHub and how they fit into the DevOps ecosystem.

Version control is an essential skill for managing application code, automation scripts, infrastructure configurations, and CI/CD pipelines.

These fundamentals will be useful as I progress toward Jenkins, Docker, Terraform, Ansible, Kubernetes, and advanced DevOps projects.

**Learning step by step. Practicing every day. Building practical DevOps skills.**

#77DaysOfDevOps #Day24 #Git #GitHub #VersionControl #DevOps #Linux #CloudComputing #Automation #CI_CD #InfrastructureAsCode #LearningInPublic
