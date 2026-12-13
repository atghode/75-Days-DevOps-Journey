# Day 25 - Git Branching, Merging, Pull Requests and Conflicts

## 1. Overview

Today I learned how Git branching and merging help developers collaborate on the same project without affecting the main application code.

In real-world software development, multiple developers work on different features, bug fixes and improvements simultaneously. Git branching allows each developer to work independently, while merging combines completed changes into the main codebase.

I also learned how Pull Requests work on GitHub, how code reviews are performed and how to identify and resolve Git merge conflicts.

**Topics Covered:**
- Git Branching
- Branch Creation and Management
- Git Switching
- Git Merging
- Fast-Forward and Three-Way Merge
- Pull Requests
- Code Reviews
- Git Merge Conflicts
- Conflict Resolution
- Local and Remote Branches
- Branch Protection Rules
- Git Rebase Basics
- Git and CI/CD Integration

## 2. Learning Objectives

By completing this lesson, I understand how to:

- Create and manage Git branches.
- Switch between different branches.
- Understand why feature branches are important.
- Merge changes from one branch into another.
- Understand fast-forward and three-way merges.
- Create and understand GitHub Pull Requests.
- Understand code review and approval processes.
- Identify and resolve merge conflicts.
- Work with local and remote branches.
- Understand how Git branching supports CI/CD pipelines.

## 3. What is Git Branching?

Git branching allows developers to create separate lines of development within the same repository.

Instead of modifying the main application directly, developers create a separate branch for their work.

For example:

```text
my-project/
    app.py
    login.py
    monitoring.py
    README.md
```

Suppose the main application is running properly and a developer needs to implement a new login feature.

Instead of modifying the main branch, the developer creates a separate branch:

```bash
git branch feature-login
```

The developer can now work on the login feature independently.

### Benefits of Branching

- Developers can work independently.
- Main application code remains protected.
- Multiple features can be developed simultaneously.
- Changes can be reviewed before merging.
- Bug fixes can be managed separately.
- Development becomes more organized.

## 4. Common Git Branch Names

| Branch | Purpose |
|---|---|
| `main` | Primary and stable application branch |
| `develop` | Integration and development branch |
| `feature-login` | New login functionality |
| `feature-payment` | Payment functionality |
| `bugfix-payment` | Fix payment-related bugs |
| `hotfix-security` | Urgent production fix |
| `release-v1.0` | Release preparation |

Branch names are conventions. Different organizations may follow different naming standards.

## 5. Important Git Branch Commands

### 5.1 Check the Current Branch

```bash
git branch
```

Example output:

```text
* main
  feature-login
```

The `*` symbol identifies the currently active branch.

### 5.2 Create a New Branch

```bash
git branch feature-login
```

This creates a new branch without switching to it.

### 5.3 Switch to Another Branch

```bash
git switch feature-login
```

This switches the working directory to the selected branch.

### 5.4 Create and Switch to a Branch

```bash
git switch -c feature-login
```

This command performs two operations:

1. Creates a new branch.
2. Switches to the new branch.

Older equivalent:

```bash
git checkout -b feature-login
```

### 5.5 List All Local Branches

```bash
git branch
```

### 5.6 Delete a Local Branch

```bash
git branch -d feature-login
```

This safely deletes a branch that Git considers merged.

Force deletion:

```bash
git branch -D feature-login
```

Use force deletion carefully because it can discard unmerged work.

## 6. Understanding Git Branching Architecture

Example:

```text
                 C1 ---- C2  (main)
                /
Initial Commit
                \
                 F1 ---- F2  (feature-login)
```

Explanation:

- Initial Commit: Starting point of the project.
- C1 and C2: Commits made on the main branch.
- F1 and F2: Commits made on the feature-login branch.
- Both branches maintain their own development history.

Once the feature is completed and tested, it can be merged into the main branch.

## 7. What is Git Merging?

Git merging combines changes from one branch into another branch.

Example:

A developer creates a feature branch:

```bash
git switch -c feature-login
```

After completing the feature, the developer wants to integrate it into main.

First, switch to the target branch:

```bash
git switch main
```

Merge the feature branch:

```bash
git merge feature-login
```

Now the changes from `feature-login` are integrated into `main`.

**Important:** The branch you are currently on is the branch that receives the changes.

## 8. Types of Git Merge

### 8.1 Fast-Forward Merge

A fast-forward merge happens when the target branch has not moved forward independently since the feature branch was created.

Example:

```text
A ---- B ---- C  (main after merge)
       |
       C  (feature branch before merge)
```

Git can simply move the main branch reference forward.

Command:

```bash
git switch main
git merge feature-login
```

### 8.2 Three-Way Merge

A three-way merge occurs when both branches have developed independently after their common ancestor.

Example:

```text
          B ---- D  (main)
         /
A ------
         \
          C ---- E  (feature-login)
```

Git uses:
- The common ancestor.
- The latest commit from the main branch.
- The latest commit from the feature branch.

Git combines the changes and may create a new merge commit.

**Difference:**

| Fast-Forward Merge | Three-Way Merge |
|---|---|
| Moves the branch pointer forward | Combines diverged histories |
| No separate merge commit is normally required | Usually creates a merge commit |
| Requires no independent target-branch commits | Handles changes on both branches |

## 9. What is a Pull Request?

A Pull Request (PR) is a request to integrate changes from one branch into another branch.

GitHub provides Pull Requests to support collaboration and code review.

Example:

```text
Source Branch: feature-login
Target Branch: main
```

A developer completes a feature and pushes the branch to GitHub.

The developer then creates a Pull Request asking the team to review and merge the changes.

### Pull Request Workflow

1. Create a feature branch.
2. Develop the required functionality.
3. Test the code.
4. Commit the changes.
5. Push the feature branch to GitHub.
6. Create a Pull Request.
7. Request a code review.
8. Address review comments.
9. Obtain required approval.
10. Merge the Pull Request.

### Benefits of Pull Requests

- Code quality improvement.
- Team collaboration.
- Review before merging.
- Early identification of bugs.
- Better tracking of code changes.
- Controlled integration into the main branch.

**Important:** Pull Requests are provided by platforms such as GitHub, GitLab and Bitbucket. They are not Git commands.

## 10. What is a Git Merge Conflict?

A merge conflict occurs when Git cannot automatically combine changes from different branches.

Example:

The main branch contains:

```python
message = "Hello World"
```

The feature branch changes it to:

```python
message = "Hello DevOps"
```

Meanwhile, another developer changes the same line in main:

```python
message = "Hello Production"
```

When the branches are merged, Git cannot determine which version should be retained.

This is called a merge conflict.

### Git Conflict Markers

Git may display:

```text
<<<<<<< HEAD
message = "Hello Production"
=======
message = "Hello DevOps"
>>>>>>> feature-login
```

Meaning:

| Marker | Explanation |
|---|---|
| `<<<<<<< HEAD` | Beginning of the current branch content |
| `=======` | Separates the two versions |
| `>>>>>>> feature-login` | End of the incoming branch content |

## 11. How to Resolve a Git Merge Conflict

### Step 1: Check Repository Status

```bash
git status
```

Git identifies the files containing conflicts.

### Step 2: Open the Conflicted File

```bash
nano app.py
```

Alternatively, open the file using VS Code.

```bash
code app.py
```

### Step 3: Review Both Versions

Understand the changes made by each branch.

Choose the correct code or combine both versions.

Example final content:

```python
message = "Hello DevOps Production"
```

### Step 4: Remove Conflict Markers

Remove:

```text
<<<<<<< HEAD
=======
>>>>>>> feature-login
```

Save the corrected file.

### Step 5: Stage the Resolved File

```bash
git add app.py
```

### Step 6: Complete the Merge

```bash
git commit -m "Resolve merge conflict"
```

### Step 7: Verify

```bash
git status
git log --oneline
```

The conflict is now resolved and the merge is committed.

**Important:** Never blindly select one side of a conflict. Understand the code and test the final result.

## 12. Git Merge vs Git Rebase

Both merge and rebase integrate changes from another branch, but their approaches are different.

### Git Merge

```bash
git switch main
git merge feature-login
```

- Combines branch histories.
- Preserves the original branching structure.
- May create a merge commit.
- Generally suitable for integrating shared work.

### Git Rebase

```bash
git switch feature-login
git rebase main
```

- Replays feature commits on top of another base.
- Creates new commit identities for replayed commits.
- Usually produces a more linear history.
- Changes commit history.

| Git Merge | Git Rebase |
|---|---|
| Combines histories | Replays commits |
| Preserves branch structure | Produces a linear history |
| May create a merge commit | Usually avoids a merge commit |
| Does not rewrite existing commits | Rewrites the rebased commits |

**Safety Note:** Avoid rebasing commits that other developers are already using unless your team has agreed on that workflow.

## 13. Local and Remote Branches

A local branch exists in your local Git repository.

A remote-tracking branch represents the state of a branch on a remote repository such as GitHub.

Example:

```text
Local Branch: feature-login
Remote Branch: origin/feature-login
```

### List Local Branches

```bash
git branch
```

### List Remote-Tracking Branches

```bash
git branch -r
```

### List All Branches

```bash
git branch -a
```

### Push a Feature Branch

```bash
git push -u origin feature-login
```

The `-u` option establishes upstream tracking for the branch.

### Fetch Remote Changes

```bash
git fetch origin
```

Fetch downloads remote updates but does not integrate them into the current branch.

### Pull Remote Changes

```bash
git pull
```

Pull fetches remote updates and integrates them into the current branch.

## 14. Complete Git Feature Branch Workflow

Example: A DevOps engineer needs to add a server monitoring script to an existing GitHub repository.

### Step 1: Clone the Repository

```bash
git clone https://github.com/USERNAME/devops-learning.git
```

Replace `USERNAME` with your GitHub username and use your actual repository URL.

### Step 2: Enter the Project Directory

```bash
cd devops-learning
```

### Step 3: Check the Current Branch

```bash
git branch
```

### Step 4: Create a Feature Branch

```bash
git switch -c feature-monitoring
```

### Step 5: Create a Monitoring Script

```bash
touch monitoring.sh
```

### Step 6: Add Script Content

```bash
echo '#!/bin/bash' > monitoring.sh
echo 'echo "Monitoring server"' >> monitoring.sh
```

### Step 7: Check Changes

```bash
git status
```

### Step 8: Stage Changes

```bash
git add monitoring.sh
```

### Step 9: Commit Changes

```bash
git commit -m "Add server monitoring script"
```

### Step 10: Push the Feature Branch

```bash
git push -u origin feature-monitoring
```

### Step 11: Create a Pull Request

Open your GitHub repository.

- Select Pull Requests.
- Click New Pull Request.
- Select `main` as the base branch.
- Select `feature-monitoring` as the compare branch.
- Review the changes.
- Create the Pull Request.

### Step 12: Review and Merge

After required reviews and checks are successful, merge the Pull Request.

### Step 13: Update the Local Main Branch

```bash
git switch main
git pull origin main
```

### Step 14: Delete the Feature Branch

Local deletion:

```bash
git branch -d feature-monitoring
```

Remote deletion:

```bash
git push origin --delete feature-monitoring
```

Only delete branches when they are no longer needed.

## 15. Git Branch Protection Rules

In professional environments, the main branch is often protected to prevent accidental or unreviewed changes.

Common branch protection rules include:

- Require Pull Requests before merging.
- Require approval from reviewers.
- Require automated tests to pass.
- Prevent force pushes.
- Prevent accidental branch deletion.
- Require specific status checks.

Example:

A developer cannot directly push changes to `main`. The developer must create a Pull Request, obtain approval and pass the required checks.

These rules help maintain production code quality.

## 16. Git and CI/CD Integration

Git branching plays an important role in DevOps automation.

Example company workflow:

```text
Developer creates feature branch
             |
             v
       Developer commits
             |
             v
      Push branch to GitHub
             |
             v
       Create Pull Request
             |
             v
       Code Review and Tests
             |
             v
       Merge into main
             |
             v
        CI/CD Pipeline
             |
             v
       Build Docker Image
             |
             v
       Deploy Application
             |
             v
          Production
```

### Role of DevOps Tools

| Tool | Usage |
|---|---|
| Git | Version control and branching |
| GitHub | Repository hosting and Pull Requests |
| Jenkins | Automated build and deployment pipelines |
| Docker | Application containerization |
| Terraform | Infrastructure as Code |
| Ansible | Configuration management |
| Kubernetes | Container orchestration |
| GitHub Actions | Automated workflows |

Example:

When code is merged into the main branch, Jenkins can detect the update and automatically trigger a pipeline.

The pipeline may:
1. Pull the latest source code.
2. Run automated tests.
3. Build a Docker image.
4. Push the image to a registry.
5. Deploy the application.

## 17. Common Git Errors and Troubleshooting

### Problem 1: Trying to Merge from the Wrong Branch

Check:

```bash
git branch
```

Solution:

```bash
git switch main
git merge feature-login
```

### Problem 2: Uncommitted Changes While Switching Branches

Check:

```bash
git status
```

Solution: Commit your changes or temporarily save them.

```bash
git stash
```

Restore the saved changes:

```bash
git stash pop
```

### Problem 3: Merge Conflict

Check:

```bash
git status
```

Resolve the affected files, then:

```bash
git add .
git commit -m "Resolve merge conflict"
```

### Problem 4: Abort an Unfinished Merge

```bash
git merge --abort
```

This attempts to return to the state before the merge started. It is not a replacement for saving uncommitted work.

### Problem 5: Push Rejected Because the Remote Has New Changes

First integrate the remote changes:

```bash
git pull --rebase
```

Then push:

```bash
git push
```

If a conflict occurs during rebase:

```bash
git add .
git rebase --continue
```

Do not use force push as the first solution.

## 18. Important Git Commands – Quick Revision

| Command | Purpose |
|---|---|
| `git branch` | List local branches |
| `git branch feature-x` | Create a branch |
| `git switch feature-x` | Switch branches |
| `git switch -c feature-x` | Create and switch |
| `git branch -d feature-x` | Delete a merged branch |
| `git merge feature-x` | Merge a branch |
| `git status` | Check repository status |
| `git log --oneline` | View commit history |
| `git log --oneline --graph --all` | View branch history |
| `git branch -r` | List remote-tracking branches |
| `git fetch origin` | Download remote updates |
| `git pull` | Fetch and integrate changes |
| `git push -u origin feature-x` | Push and track a branch |
| `git merge --abort` | Abort an unfinished merge |
| `git rebase main` | Rebase current branch onto main |
| `git push origin --delete feature-x` | Delete a remote branch |

## 19. Practical Learning Checklist

- [ ] Understand what Git branching means.
- [ ] Understand main and feature branches.
- [ ] Check the current branch using `git branch`.
- [ ] Create a new branch.
- [ ] Switch branches using `git switch`.
- [ ] Create and switch using `git switch -c`.
- [ ] List all local branches.
- [ ] Understand branch naming conventions.
- [ ] Delete a merged local branch.
- [ ] Understand Git merging.
- [ ] Perform a fast-forward merge.
- [ ] Understand a three-way merge.
- [ ] Understand Pull Requests.
- [ ] Understand code review and approval.
- [ ] Understand merge conflicts.
- [ ] Identify Git conflict markers.
- [ ] Resolve a conflict in VS Code.
- [ ] Stage and commit resolved changes.
- [ ] Understand `git merge --abort`.
- [ ] Understand local and remote branches.
- [ ] Push a feature branch to GitHub.
- [ ] Understand `git fetch` and `git pull`.
- [ ] Understand branch protection rules.
- [ ] Understand how Git branching connects to CI/CD.
- [ ] Complete the Day 25 practical lab.
- [ ] Review Git commands and troubleshooting.

## 20. Key Takeaways

Today I learned that Git branching is essential for managing development work in a collaborative environment.

Important concepts:

1. Branches allow developers to work independently.
2. Git merge combines changes from different branches.
3. Pull Requests provide a structured code review process.
4. Merge conflicts happen when Git cannot automatically combine changes.
5. Conflict resolution requires reviewing and correcting the affected code.
6. Remote branches help developers collaborate through GitHub.
7. Branch protection rules help protect production code.
8. Git branching supports automated CI/CD workflows.

## 21. Conclusion

Day 25 helped me understand how Git branching, merging, Pull Requests and conflict resolution work in real-world software development.

These concepts are important for DevOps engineers because source code management is the foundation of automated build, testing and deployment pipelines.

I will continue practicing these commands and workflows to strengthen my Git and GitHub skills as part of my 77-day DevOps learning journey.

**Learning Progress: Day 25/77**

#DevOps #Git #GitHub #GitBranching #GitMerge #PullRequest #MergeConflict #VersionControl #CICD #Jenkins #DevOpsLearning #ContinuousIntegration #ContinuousDeployment #LearningJourney
