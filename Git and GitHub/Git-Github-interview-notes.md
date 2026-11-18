# GIT & GITHUB – INTERVIEW NOTES

**Target Roles:** DevOps Engineer | Cloud Engineer | SRE | Platform Engineer  
**Experience Level:** 1–3 Years

---

# 1. GIT FUNDAMENTALS

## What is Git?

Git is a distributed version control system used to track changes in source code and collaborate with developers.

**Benefits:**
- Tracks code changes.
- Maintains version history.
- Supports branching and merging.
- Enables collaboration.
- Helps recover previous versions.
- Integrates with CI/CD pipelines.

## What is GitHub?

GitHub is a cloud-based platform for hosting Git repositories and collaborating on software development.

**Git vs GitHub**

| Git | GitHub |
|---|---|
| Version control system | Git repository hosting platform |
| Works locally | Primarily cloud-based collaboration |
| Tracks code changes | Hosts repositories and collaboration tools |
| Command-line tool | Web interface, APIs and Git hosting |
| Open-source software | GitHub is a Microsoft-owned platform |

Other Git hosting platforms include GitLab, Bitbucket and Azure Repos.

## What is a Repository?

A repository is a location where project files and their version history are stored.

Types:
- Local repository – Stored on your machine.
- Remote repository – Hosted on GitHub or another Git server.

## What is a Commit?

A commit is a saved snapshot of changes in a Git repository.

```bash
git status
git add .
git commit -m "Add application configuration"
git log --oneline
```

---

# 2. GIT ARCHITECTURE AND WORKFLOW

Git has three important areas:

1. Working Directory – Where files are created or modified.
2. Staging Area – Where selected changes are prepared for commit.
3. Local Repository – Where commits are stored.

**Basic Git workflow:**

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
Remote Repository (GitHub)
```

## Important Git Commands

```bash
# Initialize repository
git init

# Check repository status
git status

# Add one file
git add file.txt

# Add all changes
git add .

# Commit changes
git commit -m "Initial commit"

# View commit history
git log

# Compact commit history
git log --oneline

# Show changes not staged
git diff

# Show staged changes
git diff --staged
```

---

# 3. GIT CONFIGURATION

## Configure Username and Email

```bash
# Set global username
git config --global user.name "Hariharan"

# Set global email
git config --global user.email "hari@example.com"

# View configuration
git config --list

# Check a specific setting
git config user.name
```

Configuration levels:
- System – Applies to all users.
- Global – Applies to the current user.
- Local – Applies to the current repository.

Local repository settings override global settings, which override system settings.

---

# 4. GIT BRANCHING

## What is a Branch?

A branch is an independent line of development that allows developers to work on features or fixes without directly changing the main development branch.

Common branches:
- `main` – Production-ready code.
- `develop` – Integration branch in some workflows.
- `feature/login` – New feature development.
- `bugfix/payment` – Bug fixes.
- `hotfix/security` – Urgent production fixes.

## Branch Commands

```bash
# List local branches
git branch

# List all branches
git branch -a

# Create a branch
git branch feature/login

# Switch branch
git switch feature/login

# Create and switch
git switch -c feature/login

# Delete a branch
git branch -d feature/login

# Force delete a branch
git branch -D feature/login

# Rename current branch
git branch -m new-name
```

## Interview Question: Why do we use branches?

### Interviewer:

> Why do you create separate branches instead of directly modifying the main branch?

### ✅ Answer

> Branches allow developers to work independently without affecting the main codebase.
>
> I create feature branches for new development and bug-fix branches for corrections.
>
> After development and testing, I raise a pull request for code review.
>
> Once approved and validated through CI/CD checks, the changes are merged into the target branch.

---

# 5. GIT MERGING

## What is Git Merge?

Git merge combines changes from one branch into another.

Example:

```bash
# Switch to main
git switch main

# Merge feature branch
git merge feature/login
```

## Types of Merge

**Fast-forward merge:**

Occurs when the target branch has no new commits since the feature branch was created. Git simply moves the branch pointer forward.

**Three-way merge:**

Git uses the common ancestor and the two branch tips to create a merge commit.

## Merge vs Rebase

| Merge | Rebase |
|---|---|
| Combines branch histories | Replays commits on another base |
| May create a merge commit | Creates new commit IDs |
| Preserves branch topology | Creates a more linear history |
| Generally safe for shared branches | Avoid rebasing shared commits |

---

# 6. GIT REBASE

## What is Git Rebase?

Rebase moves or replays commits from one branch on top of another branch.

Example:

```bash
# Switch to feature branch
git switch feature/login

# Update feature branch using main
git rebase main
```

**Advantages:**
- Creates a cleaner, linear history.
- Avoids unnecessary merge commits.
- Makes commit history easier to follow.

**Important:** Rebasing rewrites commit history. Avoid rebasing commits that other developers are already using unless the team has agreed on the workflow.

## Merge vs Rebase Interview Question

### Interviewer:

> What is the difference between Git merge and Git rebase?

### ✅ Answer

> Merge combines the histories of two branches and may create a merge commit.
>
> Rebase replays commits from one branch on top of another branch, creating a linear history.
>
> I generally use merge for integrating shared branches and rebase when updating my local feature branch, provided the commits have not been shared.

---

# 7. GIT CONFLICT RESOLUTION

## What is a Merge Conflict?

A merge conflict occurs when Git cannot automatically combine changes, commonly because different branches modify the same lines of a file.

## How to Resolve a Conflict

```bash
# Start merge
git switch main
git merge feature/login

# Check conflicting files
git status
```

Git may mark the conflicting section like this:

```text
<<<<<<< HEAD
Current branch content
=======
Incoming branch content
>>>>>>> feature/login
```

Steps:
1. Open the conflicting file.
2. Review both changes.
3. Decide the correct final content.
4. Remove conflict markers.
5. Stage the resolved file.
6. Complete the merge commit.

```bash
git add file.txt
git commit
```

For a rebase conflict:

```bash
# Resolve files and stage them
git add file.txt

# Continue rebase
git rebase --continue

# Abort if necessary
git rebase --abort
```

## Interview Question: How do you resolve merge conflicts?

### Interviewer:

> Two developers modified the same file, and Git reports a merge conflict. What will you do?

### ✅ Answer

> First, I check the conflicting files using `git status`.
>
> I open each file and compare the changes from both branches.
>
> I discuss with the relevant developer if the intended behavior is unclear.
>
> I resolve the conflict, remove conflict markers, stage the files and complete the merge.
>
> Finally, I run tests and verify that the application works correctly.

---

# 8. UNDOING GIT CHANGES

Understanding `restore`, `reset` and `revert` is very important for DevOps interviews.

## Git Restore

Used to discard unstaged changes or unstage files.

```bash
# Discard unstaged changes in a file
git restore file.txt

# Unstage a file
git restore --staged file.txt
```

## Git Reset

Moves the current branch pointer to another commit. Depending on the mode, it also changes the staging area and working directory.

```bash
# Soft reset: keep changes staged
git reset --soft HEAD~1

# Mixed reset: keep changes unstaged (default)
git reset HEAD~1

# Hard reset: discard tracked changes
git reset --hard HEAD~1
```

**Warning:** `git reset --hard` can permanently discard uncommitted changes. Use it carefully.

## Git Revert

Creates a new commit that reverses the changes introduced by an earlier commit.

```bash
# Revert a specific commit
git revert <commit-id>

# Revert the latest commit
git revert HEAD
```

## Reset vs Revert

| Reset | Revert |
|---|---|
| Moves branch pointer | Creates a new commit |
| Rewrites local history | Preserves existing history |
| Useful for local cleanup | Safer for shared branches |
| Can discard changes | Reverses changes through a new commit |

## Interview Question: How do you undo a commit in production?

### Interviewer:

> A developer pushed a faulty commit to the main branch. How will you undo it safely?

### ✅ Answer

> First, I identify the faulty commit using `git log`.
>
> Since the commit is already shared, I prefer `git revert` instead of resetting the shared branch.
>
> This creates a new commit that reverses the faulty changes without rewriting existing history.
>
> I run the required tests and push the revert commit through the approved workflow.

```bash
git log --oneline
git revert <commit-id>
git push origin main
```

---

# 9. GIT STASH

## What is Git Stash?

Git stash temporarily stores uncommitted changes so you can switch branches or perform another task without committing those changes.

```bash
# Save changes
git stash

# Save with a message
git stash push -m "Temporary login changes"

# List stashes
git stash list

# Apply latest stash and keep it
git stash apply

# Apply and remove latest stash
git stash pop

# Delete a stash
git stash drop

# Delete all stashes
git stash clear
```

**Note:** By default, untracked files are not included in a stash. Use `git stash -u` to include them.

---

# 10. GIT FETCH, PULL AND PUSH

## Git Fetch

Downloads changes from a remote repository without merging them into the current branch.

```bash
git fetch origin
```

## Git Pull

Fetches remote changes and integrates them into the current branch. By default, Git generally uses merge behavior unless configured otherwise.

```bash
git pull origin main
```

## Git Push

Uploads local commits to a remote repository.

```bash
git push origin main
```

## Fetch vs Pull

| Fetch | Pull |
|---|---|
| Downloads remote changes | Downloads and integrates changes |
| Does not modify current branch automatically | Updates current branch |
| Allows inspection before integration | Combines fetching and integration |

## Interview Question: What is the difference between fetch and pull?

### Interviewer:

> What is the difference between git fetch and git pull?

### ✅ Answer

> `git fetch` downloads the latest remote changes but does not automatically merge them into my current branch.
>
> `git pull` fetches the changes and integrates them into the current branch.
>
> I use fetch when I want to inspect remote changes before integrating them.

---

# 11. GIT REMOTE REPOSITORIES

## What is a Remote?

A remote is a reference to another Git repository, commonly hosted on GitHub.

```bash
# List remotes
git remote -v

# Add remote
git remote add origin <repository-url>

# Change remote URL
git remote set-url origin <repository-url>

# Remove remote
git remote remove origin

# Push branch
git push -u origin main

# Download remote information
git fetch origin
```

`origin` is simply the conventional default name for a remote. It is not mandatory.

## Clone vs Fork

| Clone | Fork |
|---|---|
| Creates a local copy of a repository | Creates your own hosted copy of another user's repository |
| Used to work locally | Commonly used for contributing to projects without direct write access |
| Does not create a new GitHub repository | Creates a separate repository under your account or organization |

## Git Clone

```bash
git clone <repository-url>

# Clone a specific branch
git clone -b develop <repository-url>
```

---

# 12. GITHUB FUNDAMENTALS

## What is GitHub?

GitHub provides Git repository hosting, collaboration and development automation features.

Important features:
- Repositories.
- Branches.
- Pull Requests.
- Issues.
- Actions.
- Releases.
- Tags.
- Wiki.
- Projects.
- Code review.
- Branch protection rules.
- Secrets and variables.

## What is a Pull Request (PR)?

A pull request is a request to merge changes from one branch into another branch.

Typical workflow:

1. Create feature branch.
2. Make code changes.
3. Commit changes.
4. Push feature branch to GitHub.
5. Create pull request.
6. Review code.
7. Run automated checks.
8. Approve and merge PR.

```bash
git switch -c feature/payment
git add .
git commit -m "Add payment integration"
git push -u origin feature/payment
```

## What is Code Review?

Code review is the process of checking code changes before merging.

It helps identify:
- Bugs.
- Security issues.
- Code quality problems.
- Configuration mistakes.
- Performance issues.

## What is Branch Protection?

Branch protection rules help prevent unsafe changes to important branches.

Common controls:
- Require pull requests.
- Require approvals.
- Require successful status checks.
- Restrict force pushes.
- Restrict branch deletion.

---

# 13. GITHUB ACTIONS AND CI/CD

## What is GitHub Actions?

GitHub Actions is a CI/CD automation platform used to build, test and deploy applications based on repository events.

## Important Components

| Component | Description |
|---|---|
| Workflow | Automated process defined in YAML |
| Event | Trigger for workflow execution |
| Job | Group of steps executed on a runner |
| Step | Individual task in a job |
| Action | Reusable unit of automation |
| Runner | Machine that executes jobs |
| Secret | Sensitive value stored securely |

## Common GitHub Actions Events

- `push`
- `pull_request`
- `workflow_dispatch`
- `schedule`
- `release`

## Sample GitHub Actions Workflow

Create:

`.github/workflows/ci.yml`

```yaml
name: Application CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Build application
        run: |
          mvn clean package
```

**Workflow explanation:**
1. Workflow triggers on push or pull request to main.
2. GitHub provisions an Ubuntu runner.
3. Checkout downloads repository code.
4. Java is configured.
5. Maven builds the application.

**Note:** For production workflows, use approved action versions and pin third-party actions to verified commit SHAs where required by your security policy.

## Interview Question: Explain GitHub Actions CI/CD.

### Interviewer:

> How do you implement CI/CD using GitHub Actions?

### ✅ Answer

> I create a workflow YAML file inside `.github/workflows`.
>
> I configure triggers such as push or pull request.
>
> The workflow runs on a GitHub-hosted or self-hosted runner.
>
> It checks out the code, installs dependencies, builds the application and executes tests.
>
> Additional steps can perform code quality checks, security scans, Docker image builds and deployment.
>
> I store sensitive credentials in GitHub Secrets or use OIDC-based authentication where supported.

---

# 14. GIT TAGS AND RELEASES

## What is a Git Tag?

A tag identifies a specific commit, commonly used to mark software releases.

Types:
- Lightweight tag.
- Annotated tag.

```bash
# Create lightweight tag
git tag v1.0.0

# Create annotated tag
git tag -a v1.0.0 -m "Release version 1.0.0"

# List tags
git tag

# Push a tag
git push origin v1.0.0

# Push all tags
git push origin --tags

# Delete local tag
git tag -d v1.0.0

# Delete remote tag
git push origin --delete v1.0.0
```

## What is a GitHub Release?

A GitHub Release is a published version of a project, usually associated with a Git tag and release notes or downloadable artifacts.

---

# 15. GITIGNORE

## What is .gitignore?

`.gitignore` specifies intentionally untracked files that Git should ignore.

Example:

```gitignore
# Environment files
.env
.env.*

# Dependencies
node_modules/

# Build files
target/
dist/

# Logs
*.log

# Python cache
__pycache__/
*.pyc

# Terraform
.terraform/
*.tfstate
*.tfstate.*

# IDE files
.vscode/
.idea/
```

**Important:** `.gitignore` does not automatically stop tracking files that are already tracked.

To stop tracking a file without deleting the local copy:

```bash
git rm --cached .env
git commit -m "Stop tracking environment file"
```

## Interview Question: Why should we not push secrets to GitHub?

### Interviewer:

> A developer accidentally committed AWS credentials to GitHub. What will you do?

### ✅ Answer

> First, I immediately revoke or rotate the exposed credentials because deleting the file from the latest commit does not remove the secret from Git history.
>
> I check whether the credentials were used and investigate possible unauthorized activity.
>
> I remove the secret from the repository and history using an approved history-rewriting procedure if necessary.
>
> I also enable secret scanning, use GitHub Secrets or OIDC for authentication and add sensitive files to `.gitignore`.

---

# 16. GIT SSH AUTHENTICATION

## What is SSH Authentication?

SSH allows secure authentication between a local machine and GitHub using a public/private key pair.

## Generate SSH Key

```bash
ssh-keygen -t ed25519 -C "hari@example.com"
```

## Start SSH Agent

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

## Display Public Key

```bash
cat ~/.ssh/id_ed25519.pub
```

Add the public key to GitHub:

**GitHub → Settings → SSH and GPG keys → New SSH key**

## Test Connection

```bash
ssh -T git@github.com
```

## Clone Using SSH

```bash
git clone git@github.com:username/repository.git
```

**Important:** Never share or upload your private key. Only the public key should be added to GitHub.

---

# 17. GIT WORKFLOWS

## Feature Branch Workflow

1. Create a feature branch.
2. Develop and commit changes.
3. Push the branch.
4. Create a pull request.
5. Review and test.
6. Merge into main.

## Git Flow

Common branches:
- `main` – Production-ready code.
- `develop` – Integration branch.
- `feature/*` – Feature development.
- `release/*` – Release preparation.
- `hotfix/*` – Urgent production fixes.

Git Flow is one branching strategy, not a mandatory Git standard.

## Trunk-Based Development

Developers integrate small changes frequently into a shared main branch or short-lived feature branches.

Benefits:
- Smaller changes.
- Faster integration.
- Reduced merge conflicts.
- Continuous delivery support.

---

# 18. IMPORTANT GIT COMMANDS – QUICK REFERENCE

| Command | Purpose |
|---|---|
| `git init` | Initialize repository |
| `git clone URL` | Clone repository |
| `git status` | Check working tree |
| `git add .` | Stage changes |
| `git commit -m "msg"` | Create commit |
| `git log --oneline` | View commit history |
| `git diff` | View unstaged changes |
| `git branch` | List branches |
| `git switch branch` | Switch branch |
| `git switch -c branch` | Create and switch |
| `git merge branch` | Merge branch |
| `git rebase main` | Rebase current branch |
| `git stash` | Temporarily save changes |
| `git stash pop` | Apply and remove latest stash |
| `git fetch` | Download remote changes |
| `git pull` | Fetch and integrate |
| `git push` | Upload commits |
| `git remote -v` | View remote URLs |
| `git restore file` | Discard unstaged changes |
| `git reset` | Move branch pointer |
| `git revert` | Reverse commit using new commit |
| `git cherry-pick ID` | Apply a specific commit |
| `git tag` | List tags |
| `git show ID` | Inspect commit or object |
| `git blame file` | Show line-by-line history |
| `git reflog` | View local reference history |
| `git clean -fd` | Remove untracked files/directories |

**Caution:** `git clean -fd` deletes untracked files. Preview first with `git clean -nd`.

---

# 19. COMMON GIT INTERVIEW QUESTIONS

### Q1. What is the difference between Git and GitHub?

**Answer:**

Git is a distributed version control system. GitHub is a platform for hosting Git repositories and enabling collaboration.

### Q2. What is the difference between git add and git commit?

**Answer:**

`git add` stages changes. `git commit` saves staged changes in the local repository.

### Q3. What is HEAD in Git?

**Answer:**

HEAD is a reference to the currently checked-out commit, usually through the current branch.

### Q4. What is a detached HEAD?

**Answer:**

A detached HEAD occurs when Git checks out a commit directly instead of a branch. New commits created in this state are not automatically attached to a branch.

### Q5. What is cherry-pick?

**Answer:**

Cherry-pick applies the changes introduced by a specific commit onto the current branch.

```bash
git cherry-pick <commit-id>
```

### Q6. What is git reflog?

**Answer:**

Reflog records updates to local Git references, helping recover commits or branch positions after accidental resets or branch changes.

```bash
git reflog
```

### Q7. What is git blame?

**Answer:**

Git blame shows which commit and author last modified each line in a file.

```bash
git blame file.txt
```

### Q8. What is the difference between origin and upstream?

**Answer:**

`origin` commonly refers to the repository cloned from. `upstream` often refers to the original repository when working with a fork. These are conventional remote names and can be changed.

### Q9. What is a bare repository?

**Answer:**

A bare repository contains Git version-control data without a working directory. It is commonly used as a central remote repository.

### Q10. What is shallow clone?

**Answer:**

A shallow clone downloads limited commit history, reducing clone time and data transfer.

```bash
git clone --depth 1 <repository-url>
```

### Q11. What is the difference between git reset and git restore?

**Answer:**

`git reset` can move the current branch pointer and modify staging state. `git restore` restores file contents in the working tree or staging area.

### Q12. What is a pull request?

**Answer:**

A pull request proposes changes from one branch into another and supports review, discussion and automated checks before merging.

### Q13. What is a protected branch?

**Answer:**

A protected branch has restrictions such as mandatory PR reviews, status checks and restrictions on force pushes or deletion.

### Q14. What is a Git submodule?

**Answer:**

A submodule allows one Git repository to include another repository at a specific commit.

### Q15. What is Git LFS?

**Answer:**

Git Large File Storage stores large files outside normal Git object storage and tracks them through pointer files.

### Q16. What is the difference between merge and squash merge?

**Answer:**

A normal merge preserves the branch's commits and history. A squash merge combines the branch changes into one new commit on the target branch.

### Q17. What is a commit hash?

**Answer:**

A commit hash is a unique identifier for a Git commit, generated using a cryptographic hash algorithm.

### Q18. Can Git track empty directories?

**Answer:**

Git tracks files, not empty directories. Teams commonly add a placeholder file such as `.gitkeep` to retain an otherwise empty directory.

### Q19. What happens when you force push?

**Answer:**

A force push updates the remote branch even when it is not a normal fast-forward update. It can overwrite remote history and affect other developers. Use `--force-with-lease` when a force push is necessary and permitted.

### Q20. What is the difference between GitHub Actions and Jenkins?

**Answer:**

GitHub Actions is integrated with GitHub and uses workflow YAML files. Jenkins is a separate automation server with a plugin ecosystem and Jenkinsfile-based pipelines. Both support CI/CD automation.

---

# 20. PRODUCTION GIT TROUBLESHOOTING SCENARIOS

# SCENARIO 1: PUSH IS REJECTED

### Interviewer:

> You try to push code, but Git rejects the push because the remote contains changes you do not have locally. What will you do?

### ✅ Answer

> First, I fetch the latest remote changes and inspect the commit history.
>
> I integrate the remote changes using merge or rebase based on the team's workflow.
>
> If conflicts occur, I resolve and test them.
>
> Then I push the updated branch.

```bash
git fetch origin
git log --oneline --graph --all
git pull --rebase origin main
git push origin main
```

# SCENARIO 2: ACCIDENTALLY COMMITTED TO MAIN

### Interviewer:

> A developer accidentally committed changes directly to the main branch. How will you handle it?

### ✅ Answer

> First, I check whether the commit has already been pushed and whether other developers are using it.
>
> If the commit is already shared, I prefer reverting it through a new commit.
>
> If it is only local and has not been shared, I can use reset carefully.
>
> I then create a feature branch, raise a pull request and ensure branch protection is configured to prevent recurrence.

# SCENARIO 3: MERGE CONFLICT

### Interviewer:

> Your pull request has merge conflicts. What will you do?

### ✅ Answer

> I fetch the latest target branch and update my feature branch.
>
> I inspect the conflicting files, compare both changes and resolve the conflicts.
>
> I stage the resolved files, complete the merge or rebase and run tests.
>
> Finally, I push the updated branch and verify that the pull request checks pass.

# SCENARIO 4: ACCIDENTALLY DELETED A BRANCH

### Interviewer:

> A developer accidentally deleted a Git branch. Can you recover it?

### ✅ Answer

> First, I check the local reflog to identify the last commit referenced by the deleted branch.
>
> If I find the commit, I recreate the branch using that commit hash.
>
> If the branch was pushed to a remote, I also check whether another clone or remote reference still contains it.

```bash
git reflog
git branch recovered-branch <commit-id>
```

# SCENARIO 5: WRONG COMMIT MESSAGE

### Interviewer:

> You committed with an incorrect commit message. How will you correct it?

### ✅ Answer

> If the commit is the latest local commit and has not been shared, I use `git commit --amend`.
>
> If it has already been pushed, I coordinate with the team before rewriting shared history.

```bash
git commit --amend -m "Correct commit message"
```

# SCENARIO 6: SECRET ACCIDENTALLY PUSHED TO GITHUB

### Interviewer:

> AWS credentials were accidentally pushed to a public GitHub repository. What will you do immediately?

### ✅ Answer

> First, I revoke or rotate the exposed credentials immediately.
>
> I check audit logs and investigate possible unauthorized access.
>
> I remove the secret from the repository and clean the Git history using an approved process.
>
> I enable secret scanning and use secure authentication methods such as OIDC instead of long-lived credentials.
>
> I also notify the security team according to the incident response procedure.

# SCENARIO 7: GIT CLONE FAILS

### Interviewer:

> You are unable to clone a GitHub repository. How will you troubleshoot it?

### ✅ Answer

> First, I verify the repository URL and network connectivity.
>
> Then I check whether the repository is private and whether my account has the required permissions.
>
> If using HTTPS, I verify the authentication method and token permissions.
>
> If using SSH, I check the SSH key configuration and test the GitHub SSH connection.
>
> Finally, I retry the clone operation.

```bash
git remote -v
ssh -T git@github.com
git clone <repository-url>
```

# SCENARIO 8: GITHUB ACTIONS WORKFLOW FAILS

### Interviewer:

> Your GitHub Actions pipeline suddenly starts failing. How will you troubleshoot it?

### ✅ Answer

> First, I open the failed workflow run and identify the job and step that failed.
>
> I inspect the logs for errors related to dependencies, permissions, secrets, runner configuration or build commands.
>
> I reproduce the issue locally if possible.
>
> I fix the root cause and rerun the workflow.
>
> Finally, I verify that all required checks pass before allowing deployment.

# SCENARIO 9: MERGED WRONG BRANCH

### Interviewer:

> A developer accidentally merged the wrong feature branch into main. What will you do?

### ✅ Answer

> First, I identify the merge commit and assess whether the changes have already been deployed.
>
> If the changes are incorrect, I use an appropriate revert procedure to undo the merge while preserving shared history.
>
> I validate the resulting code and run the required tests.
>
> I also review branch protection and pull request approval settings.

# SCENARIO 10: LARGE FILE PUSH REJECTED

### Interviewer:

> GitHub rejects your push because a file exceeds the allowed file size. What will you do?

### ✅ Answer

> First, I identify the large file and check whether it should be stored in Git.
>
> If it is a generated artifact or temporary file, I remove it from the repository.
>
> If the file needs version control, I consider Git LFS.
>
> If the large file was committed earlier, I may need to remove it from Git history using an approved history-rewriting procedure.
>
> Finally, I retry the push and verify the repository contents.

# SCENARIO 11: CI/CD PIPELINE USES OLD CODE

### Interviewer:

> Your deployment pipeline is deploying an older version of the application even though new code has been pushed. What will you investigate?

### ✅ Answer

> First, I verify the branch and commit SHA used by the pipeline.
>
> I check the workflow trigger, checkout configuration, build workspace and artifact version.
>
> I also inspect Docker image tags and deployment configuration to confirm whether an older image is being reused.
>
> I correct the pipeline to build and deploy the intended commit or immutable image digest.
>
> Finally, I verify the deployed version.

# SCENARIO 12: PERMISSION DENIED WHILE PUSHING

### Interviewer:

> You receive a permission denied error while pushing code to GitHub. What will you check?

### ✅ Answer

> First, I verify the remote repository URL.
>
> Then I check whether the correct GitHub account has write access to the repository.
>
> I verify SSH key authentication or HTTPS credentials and token permissions.
>
> For organization repositories, I also check organization SSO authorization and repository policies.
>
> After correcting authentication or access permissions, I retry the push.

---

# 21. HANDS-ON GIT AND GITHUB LABS

## LAB 1: Create a Local Repository

```bash
mkdir git-practice
cd git-practice

git init

echo "# Git Practice" > README.md

git status
git add README.md
git commit -m "Initial commit"

git log --oneline
```

**Task:** Create a repository and make your first commit.

## LAB 2: Practice Branching

```bash
git switch -c feature/login

echo "Login feature" > login.txt

git add .
git commit -m "Add login feature"

git branch
git switch main
```

**Task:** Create a feature branch and switch between branches.

## LAB 3: Practice Merge

```bash
git switch main
git merge feature/login

git log --oneline --graph
```

**Task:** Merge your feature branch into main.

## LAB 4: Practice Merge Conflict

1. Create a new branch.
2. Modify the same line in a file on both branches.
3. Commit both changes.
4. Merge the branches.
5. Resolve the conflict.

```bash
git status
git add file.txt
git commit
```

**Task:** Understand conflict markers and conflict resolution.

## LAB 5: Practice Stash

```bash
echo "Temporary changes" >> README.md

git stash push -m "Practice stash"

git stash list
git stash pop
```

**Task:** Save and restore uncommitted changes.

## LAB 6: Practice Reset and Revert

Create a test commit:

```bash
echo "Test content" > test.txt
git add test.txt
git commit -m "Add test file"
```

Try:

```bash
git log --oneline
git revert HEAD
```

**Task:** Understand how revert creates a new commit to reverse changes.

## LAB 7: Connect to GitHub

1. Create a GitHub repository.
2. Connect your local repository.
3. Push the main branch.

```bash
git remote add origin <repository-url>
git branch -M main
git push -u origin main
```

**Task:** Understand local-to-remote repository integration.

## LAB 8: Practice Pull Request Workflow

1. Create a feature branch.
2. Modify a file.
3. Commit and push changes.
4. Create a pull request on GitHub.
5. Review the changes.
6. Merge the pull request.

**Task:** Practise a real development collaboration workflow.

## LAB 9: Create a GitHub Actions Pipeline

1. Create `.github/workflows/ci.yml`.
2. Add a workflow triggered by push and pull request.
3. Add checkout and build steps.
4. Push the workflow file.
5. Open GitHub Actions.
6. Inspect the execution logs.

**Task:** Understand how code changes trigger automated CI.

## LAB 10: Build a DevOps Git Workflow

Create a sample repository:

```text
devops-git-practice/
│
├── README.md
├── app/
│   └── app.py
├── Dockerfile
├── scripts/
│   └── deploy.sh
└── .github/
    └── workflows/
        └── ci.yml
```

Practice:

1. Create feature branches.
2. Commit application changes.
3. Raise pull requests.
4. Configure branch protection.
5. Run GitHub Actions CI.
6. Build a Docker image.
7. Use GitHub Secrets or OIDC for deployment authentication.
8. Create a release tag.
9. Review the complete commit history.

---

# 22. INTERVIEW TROUBLESHOOTING FRAMEWORK

For any Git or GitHub issue, follow this approach:

1. **Understand:** Identify the failed operation – clone, pull, push, merge or pipeline.
2. **Inspect:** Check `git status`, branch and commit history.
3. **Identify:** Determine whether the issue is authentication, permissions, conflicts or incorrect history.
4. **Protect:** Avoid destructive commands on shared branches.
5. **Resolve:** Apply the appropriate Git operation.
6. **Validate:** Run tests and inspect the final changes.
7. **Push:** Update the remote repository through the approved workflow.
8. **Verify:** Confirm PR checks and deployment status.
9. **Prevent:** Use branch protection, reviews, CI checks and secret scanning.

## FINAL INTERVIEW PREPARATION CHECKLIST

- [ ] Understand Git architecture and workflow.
- [ ] Practise init, clone, add, commit and push.
- [ ] Understand branches and merging.
- [ ] Understand merge vs rebase.
- [ ] Resolve merge conflicts independently.
- [ ] Understand reset, revert and restore.
- [ ] Practise stash, fetch and pull.
- [ ] Understand GitHub pull requests and code reviews.
- [ ] Understand SSH and HTTPS authentication.
- [ ] Learn `.gitignore` and secret management.
- [ ] Understand tags and releases.
- [ ] Learn GitHub Actions fundamentals.
- [ ] Practise GitHub CI/CD workflows.
- [ ] Understand cherry-pick and reflog.
- [ ] Troubleshoot rejected pushes and permission errors.
- [ ] Complete all hands-on labs.
- [ ] Explain a complete Git-to-CI/CD workflow confidently.

**Interview goal:** Be able to independently manage Git repositories, work with branches, resolve conflicts, troubleshoot GitHub access issues, review code and explain how GitHub integrates with CI/CD pipelines.