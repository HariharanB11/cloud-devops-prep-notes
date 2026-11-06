# 03. Git and GitHub – Complete Interview Preparation Notes

**Target roles:** DevOps Engineer | AWS Cloud Engineer | SRE | Platform Engineer  
**Experience level:** 1–3 Years  
**Priority:** P1 – Essential

---

# 1. Git Fundamentals

## 1.1 What is Version Control?

Version control is a system that tracks changes made to files over time.

It helps developers:
- Track code changes.
- Restore previous versions.
- Work together without overwriting each other's work.
- Identify who changed a file and when.
- Maintain different versions of an application.

### Types of Version Control

| Type | Description |
|---|---|
| Local VCS | Tracks versions on a single machine. |
| Centralized VCS | Uses a central server, such as SVN. |
| Distributed VCS | Every developer has a complete repository copy, such as Git. |

**Interview answer:** Git is a distributed version control system that allows developers to track code changes, collaborate, maintain branches and restore previous versions.

## 1.2 What is Git?

Git is a distributed version control system created to manage source code efficiently.

Important features:
- Distributed architecture.
- Branching and merging.
- Change tracking.
- Local commits.
- Collaboration through remote repositories.
- Fast operations.

**Git vs GitHub**

| Git | GitHub |
|---|---|
| Version control tool. | Cloud-based Git hosting platform. |
| Installed locally. | Accessed through web or Git clients. |
| Tracks file changes. | Hosts repositories and collaboration features. |
| Works without internet for local operations. | Requires network connectivity for hosted operations. |
| Supports branches and commits. | Provides pull requests, issues and code reviews. |

Other Git hosting platforms include GitLab, Bitbucket and Azure Repos.

## 1.3 Git Architecture

Git uses three important working areas:

1. Working directory – where you modify files.
2. Staging area – where you prepare changes for the next commit.
3. Local repository – where committed changes are stored.

<pre>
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
</pre>

### Important commands

```bash
git status
git add app.py
git commit -m "Add application feature"
git push origin main
```

**Interview question: What is the staging area?**

The staging area is an intermediate area where we select and prepare changes before committing them to the local Git repository. It allows us to commit only selected file changes.

## 1.4 Local vs Remote Repository

- Local repository: Git repository available on your machine.
- Remote repository: Repository hosted on GitHub or another Git server.

Example:

```bash
git remote -v
git remote add origin https://github.com/user/project.git
git push -u origin main
```

## 1.5 Git Objects

Git internally stores data using four major object types.

| Object | Purpose |
|---|---|
| Blob | Stores file content. |
| Tree | Stores directory structure and references to blobs or other trees. |
| Commit | Stores a snapshot reference, parent commit information, author and message. |
| Tag | Identifies a particular commit, commonly used for releases. |

Useful command:

```bash
git cat-file -t <object-hash>
git cat-file -p <object-hash>
```

## 1.6 Git Configuration

Git configuration can be set at different levels.

| Level | Scope |
|---|---|
| System | All users on the system. |
| Global | Current user's repositories. |
| Local | Current repository only. |

Commands:

```bash
git config --global user.name "Hariharan"
git config --global user.email "email@example.com"

git config --list
git config --global --list

git config --local user.name "Developer"
git config --show-origin --list
```

Configuration precedence: local overrides global, and global overrides system.

## 1.7 .gitignore

`.gitignore` specifies files and directories Git should ignore when they are untracked.

Example:

```gitignore
# Environment files
.env
.env.*

# Python
__pycache__/
*.pyc
venv/

# Terraform
.terraform/
*.tfstate
*.tfstate.*
*.tfvars

# Logs
*.log

# Build files
dist/
build/
```

Important: `.gitignore` does not automatically stop tracking files that were already committed.

To stop tracking a file without deleting the local copy:

```bash
git rm --cached .env
git commit -m "Stop tracking environment file"
```

**DevOps best practice:** Never commit passwords, private keys, access tokens, Terraform state files containing secrets or production credentials.

---

# 2. Essential Git Commands

## 2.1 Initialize and Clone

```bash
# Initialize a repository
git init

# Clone an existing repository
git clone https://github.com/user/project.git

# Clone into a custom directory
git clone https://github.com/user/project.git my-project

# Clone a specific branch
git clone -b develop https://github.com/user/project.git
```

## 2.2 Check Repository Status

```bash
git status
git status -sb
```

Shows modified, staged, untracked and branch information.

## 2.3 Add and Commit Changes

```bash
# Stage a specific file
git add app.py

# Stage all changes
git add .

# Stage tracked and untracked changes
git add -A

# Commit staged changes
git commit -m "Add login functionality"

# Stage tracked modifications and commit
git commit -am "Update configuration"
```

Note: `git commit -am` does not include new untracked files.

## 2.4 Push, Pull and Fetch

```bash
# Upload local commits
git push origin main

# Download remote changes and integrate them
git pull origin main

# Download remote changes without integrating
git fetch origin

# Push and set upstream branch
git push -u origin feature/login
```

### Difference between fetch and pull

| Fetch | Pull |
|---|---|
| Downloads remote updates. | Downloads and integrates remote updates. |
| Does not modify your current branch directly. | Updates your current branch through merge or rebase. |
| Safer for inspecting changes first. | Convenient for synchronizing work. |

**Recommended practice:** Use `git fetch` first when you want to inspect incoming changes before integrating them.

## 2.5 Branch Management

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
git switch -c feature/payment

# Delete merged branch
git branch -d feature/login

# Force delete branch
git branch -D feature/login

# Rename current branch
git branch -m new-name
```

Older alternative:

```bash
git checkout -b feature/login
```

Prefer `git switch` for branch switching and `git restore` for restoring files.

## 2.6 Merge

Merge combines changes from one branch into another.

```bash
git switch main
git merge feature/login
```

A merge can create a merge commit or perform a fast-forward update.

## 2.7 Rebase

Rebase moves or replays commits on top of another branch.

```bash
git switch feature/login
git fetch origin
git rebase origin/main
```

Rebase creates new commit IDs for the replayed commits.

**Important:** Avoid rebasing shared branches unless the team explicitly agrees to it.

## 2.8 Git Log and Diff

```bash
# Commit history
git log

# Compact history
git log --oneline

# Graph view
git log --oneline --graph --all

# Show a particular commit
git show <commit-id>

# Show unstaged changes
git diff

# Show staged changes
git diff --staged

# Compare two branches
git diff main..develop
```

## 2.9 Git Stash

Stash temporarily saves working changes without creating a commit.

```bash
# Save changes
git stash

# Save with a message
git stash push -m "Temporary API changes"

# List stashes
git stash list

# Apply latest stash and keep it
git stash apply

# Apply latest stash and remove it from stash list
git stash pop

# Delete a stash
git stash drop

# Delete all stashes
git stash clear
```

**Use case:** You are working on a feature but need to switch branches immediately to fix a production issue. Stash your unfinished changes, switch branches and fix the issue.

## 2.10 Git Reset

Reset moves the current branch pointer to another commit and can also modify the staging area and working directory.

```bash
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
```

| Type | Commit history | Staging area | Working directory |
|---|---|---|---|
| Soft | Moves back | Keeps changes staged | Keeps changes |
| Mixed | Moves back | Unstages changes | Keeps changes |
| Hard | Moves back | Resets | Discards tracked changes |

Default reset mode is mixed.

**Warning:** `git reset --hard` can permanently discard uncommitted work. Use it carefully.

## 2.11 Git Revert

Revert creates a new commit that reverses the changes introduced by an earlier commit.

```bash
git revert <commit-id>
```

Useful for safely undoing changes in shared branches because it preserves existing commit history.

## 2.12 Cherry-pick

Cherry-pick applies a specific commit from another branch to your current branch.

```bash
git switch release
git cherry-pick <commit-id>
```

Use case: A bug fix is committed in the development branch, but the same fix is needed in the release branch.

## 2.13 Git Tags

Tags mark important commits, commonly for software releases.

```bash
# Lightweight tag
git tag v1.0.0

# Annotated tag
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

## 2.14 Git Remote

```bash
git remote -v

git remote add origin https://github.com/user/project.git

git remote set-url origin https://github.com/user/new-project.git

git remote remove origin
```

## 2.15 Git Clean

Removes untracked files and directories.

```bash
# Preview what will be deleted
git clean -n

# Delete untracked files
git clean -f

# Delete untracked files and directories
git clean -fd
```

**Warning:** Git clean can permanently remove untracked files. Always preview first.

---

# 3. Branching and Collaboration

## 3.1 What is a Git Branch?

A branch is a movable reference to a commit. It allows developers to work independently without directly changing the main development line.

Example:

```text
main
 |
 A ---- B ---- C
              |
              +---- feature/login
              |
              +---- bugfix/payment
```

Typical branch names:

- `main` – stable production-ready code.
- `develop` – integration branch.
- `feature/login` – new functionality.
- `bugfix/payment` – bug fixes.
- `hotfix/security` – urgent production fixes.
- `release/v1.0` – release preparation.

## 3.2 GitFlow Workflow

GitFlow is a branching model that uses separate branches for development, releases and production fixes.

Main branches:

| Branch | Purpose |
|---|---|
| Main | Production-ready code. |
| Develop | Integration of upcoming features. |
| Feature | Development of individual features. |
| Release | Release testing and preparation. |
| Hotfix | Urgent production fixes. |

Example:

```text
main
  |
  +---- develop
          |
          +---- feature/login
          |
          +---- feature/payment
          |
          +---- release/v1.0
```

Typical workflow:

1. Create feature branch from develop.
2. Implement feature.
3. Push feature branch.
4. Open pull request.
5. Review and merge into develop.
6. Create release branch.
7. Test and fix release issues.
8. Merge release into main and develop.
9. Create release tag.

## 3.3 Trunk-Based Development

Trunk-based development is a workflow where developers frequently integrate small changes into a shared main branch or short-lived feature branches.

Characteristics:
- Small and frequent commits.
- Short-lived branches.
- Continuous integration.
- Automated testing.
- Feature flags for incomplete functionality.

### GitFlow vs Trunk-Based Development

| GitFlow | Trunk-Based |
|---|---|
| Multiple long-lived branches. | One primary shared branch. |
| Suitable for structured release cycles. | Suitable for frequent deployments. |
| More complex branching. | Simpler branching. |
| Integration may happen less frequently. | Frequent integration reduces divergence. |

## 3.4 Pull Requests (PRs)

A pull request is a request to merge changes from one branch into another.

Typical PR workflow:

1. Create a feature branch.
2. Make code changes.
3. Commit changes.
4. Push the branch to GitHub.
5. Open a pull request.
6. Run automated CI checks.
7. Review code.
8. Resolve review comments.
9. Merge the PR.

### What is a Code Review?

Code review is the process of checking code changes before merging.

Reviewers check:
- Code quality.
- Security issues.
- Performance.
- Bugs.
- Naming and standards.
- Test coverage.
- Configuration and deployment impact.

## 3.5 Branch Protection Rules

Branch protection helps prevent unsafe changes to important branches.

Common controls:
- Require pull requests.
- Require approvals.
- Require status checks to pass.
- Require conversation resolution.
- Restrict direct pushes.
- Require signed commits where appropriate.
- Restrict force pushes and branch deletion.

**DevOps example:** Configure the main branch so developers cannot directly push code. Changes must pass GitHub Actions tests and receive at least one approval before merging.

## 3.6 Merge Conflicts

A merge conflict occurs when Git cannot automatically combine changes.

Example:

Two developers modify the same lines in `app.py`.

Git may display:

```text
<<<<<<< HEAD
print("Production configuration")
=======
print("Development configuration")
>>>>>>> feature/config
```

Resolution:

1. Open the conflicted file.
2. Decide which changes should remain.
3. Remove conflict markers.
4. Test the updated file.
5. Stage the resolved file.
6. Complete the merge or rebase.

```bash
git status
git add app.py
git commit
```

For a rebase conflict:

```bash
git add app.py
git rebase --continue
```

To cancel a merge:

```bash
git merge --abort
```

To cancel a rebase:

```bash
git rebase --abort
```

## 3.7 Commit Message Standards

Good commit messages should be clear and meaningful.

Examples:

```text
Add user authentication
Fix database connection timeout
Update Docker build configuration
Improve Terraform VPC module
```

### Conventional Commits

Common format:

```text
<type>(optional-scope): description
```

Examples:

```text
feat(api): add login endpoint
fix(auth): resolve token validation issue
docs(readme): update installation steps
refactor(api): simplify request handler
test(api): add integration tests
chore(ci): update GitHub Actions workflow
```

Common types:

| Type | Purpose |
|---|---|
| feat | New feature. |
| fix | Bug fix. |
| docs | Documentation. |
| refactor | Code restructuring. |
| test | Test-related changes. |
| chore | Maintenance tasks. |
| ci | CI/CD changes. |

## 3.8 Semantic Versioning

Semantic Versioning uses:

```text
MAJOR.MINOR.PATCH
```

Example: `2.4.1`

- MAJOR: Breaking or incompatible changes.
- MINOR: New backward-compatible functionality.
- PATCH: Backward-compatible bug fixes.

Example:

- `1.0.0` – Initial release.
- `1.1.0` – Added a new feature.
- `1.1.1` – Fixed a bug.
- `2.0.0` – Introduced a breaking change.

---

# 4. Advanced Git

## 4.1 Rebase vs Merge

| Merge | Rebase |
|---|---|
| Combines branch histories. | Replays commits on another base. |
| May create a merge commit. | Creates new commit IDs for replayed commits. |
| Preserves branch history. | Produces a more linear history. |
| Suitable for shared branch integration. | Useful for updating private feature branches. |

Example:

```bash
# Merge
git switch main
git merge feature/login

# Rebase
git switch feature/login
git rebase main
```

**Interview answer:** Merge combines the histories of branches and preserves their existing commits. Rebase replays commits on top of another base, producing a linear history. I generally avoid rebasing commits that have already been shared with other developers.

## 4.2 Reset vs Revert

| Reset | Revert |
|---|---|
| Moves branch reference. | Creates a new reversing commit. |
| Can rewrite local history. | Preserves existing history. |
| Useful for local corrections. | Useful for shared branch corrections. |
| Can discard work. | Does not discard earlier commits. |

**Production best practice:** Use `git revert` to undo a bad commit already pushed to a shared production branch.

## 4.3 Interactive Rebase

Interactive rebase allows you to edit, reorder, squash or drop commits.

```bash
git rebase -i HEAD~3
```

Common options:

| Option | Purpose |
|---|---|
| pick | Keep commit. |
| reword | Change commit message. |
| edit | Stop and modify commit. |
| squash | Combine commit with previous commit. |
| fixup | Combine commit and discard its message. |
| drop | Remove commit. |

Example: Combine three small commits into one clean commit before creating a pull request.

**Warning:** Do not rewrite shared history without team agreement.

## 4.4 Detached HEAD

Detached HEAD means HEAD points directly to a commit rather than a branch.

Example:

```bash
git checkout <commit-id>
```

You can inspect historical code, but new commits may not belong to a named branch.

To preserve work:

```bash
git switch -c recovery-branch
```

## 4.5 Git Hooks

Git hooks are scripts that run automatically when specific Git events occur.

Examples:
- `pre-commit` – runs before a commit.
- `commit-msg` – validates commit messages.
- `pre-push` – runs before pushing.
- `post-merge` – runs after merging.

Common use cases:
- Run linting.
- Run unit tests.
- Validate commit messages.
- Prevent accidental commits containing secrets.

Hooks are usually stored under:

```bash
.git/hooks/
```

Note: Local hooks are not automatically shared when someone clones a repository. Teams can distribute hooks through tooling or CI checks.

## 4.6 Git LFS

Git Large File Storage manages large files outside normal Git object storage.

Useful for:
- Videos.
- Large datasets.
- Binary assets.
- Design files.

Commands:

```bash
git lfs install
git lfs track "*.psd"
git add .gitattributes
git add design.psd
git commit -m "Add design asset"
```

Git LFS requires compatible server-side support and storage configuration.

## 4.7 Git Submodules

A submodule allows one Git repository to include another repository at a specific commit.

Example:

```bash
git submodule add https://github.com/user/shared-library.git libs/shared-library

git submodule update --init --recursive

git clone --recurse-submodules https://github.com/user/project.git
```

Use case: A project depends on a separately maintained shared library.

## 4.8 Repository Backup and Recovery

Useful commands:

```bash
# List branches and commits
git log --all --oneline --graph

# Inspect reflog
git reflog

# Create a backup branch
git branch backup-before-changes

# Create a full mirror clone
git clone --mirror <repository-url>

# Update a mirror
git -C repository.git remote update
```

### What is reflog?

`git reflog` records recent movements of HEAD and branch references in the local repository.

It can help recover:
- Accidentally reset commits.
- Deleted local branch references.
- Previous HEAD positions.
- Commits no longer referenced by a branch.

Example:

```bash
git reflog
git branch recovery-branch <commit-id>
```

Recovery is not guaranteed indefinitely. Reflog entries and unreachable objects can eventually expire or be pruned. Maintain proper remote backups for important repositories.

## 4.9 Large Repository Migration

When migrating repositories between GitHub organizations or platforms:

1. Identify source and destination repositories.
2. Check repository size and file limits.
3. Verify source read permissions.
4. Verify destination write permissions.
5. Check branch and tag counts.
6. Perform a mirror clone.
7. Push to destination.
8. Verify branches, tags and commit history.
9. Validate permissions and CI/CD integrations.
10. Update developer remotes and documentation.

Example:

```bash
git clone --mirror https://github.com/old-org/project.git

cd project.git

git remote set-url origin https://github.com/new-org/project.git

git push --mirror
```

**Important:** `git push --mirror` can overwrite or delete remote references to match the local mirror. Use it only when the destination is prepared for a complete mirror synchronization.

Additional migration considerations:
- Git LFS objects may need separate migration.
- Issues, pull requests, releases, wiki pages and settings may not be migrated by Git mirror operations.
- Webhooks, secrets, deploy keys and branch protection rules may need recreation.
- Files exceeding hosting limits may require Git LFS or history cleanup.
- Plan a migration window and validate the destination before switching teams.

---

# 5. GitHub Organization and Security

## 5.1 GitHub Organizations

A GitHub organization is used to manage repositories, teams and permissions across a company.

Important features:
- Centralized repository management.
- Teams and role-based access.
- Organization security policies.
- Branch protection.
- Audit logs.
- GitHub Actions controls.
- Single sign-on integration.

## 5.2 GitHub Permissions

Common repository roles:

| Role | Typical access |
|---|---|
| Read | View and clone repositories. |
| Triage | Manage issues and pull requests without write access to code. |
| Write | Push changes and contribute. |
| Maintain | Manage repository without full administrative permissions. |
| Admin | Full repository administration. |

**Best practice:** Follow the principle of least privilege. Give users only the permissions required for their responsibilities.

## 5.3 SSH vs HTTPS Authentication

### HTTPS

Example:

```bash
git clone https://github.com/org/project.git
```

Authentication can use a personal access token or an approved credential manager.

GitHub no longer supports account passwords for Git operations over HTTPS.

### SSH

Example:

```bash
git clone git@github.com:org/project.git
```

Generate an SSH key:

```bash
ssh-keygen -t ed25519 -C "email@example.com"
```

Start the SSH agent and add the key:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

Display the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Add the public key to your GitHub account or organization-approved access configuration.

Test:

```bash
ssh -T git@github.com
```

Never share your private key.

### HTTPS vs SSH

| HTTPS | SSH |
|---|---|
| Uses HTTPS transport. | Uses SSH key authentication. |
| Commonly uses tokens. | Uses public/private key pairs. |
| Works well with credential managers. | Convenient for repeated Git operations. |
| May require token renewal. | Requires key management and authorization. |

## 5.4 Personal Access Tokens (PAT)

A personal access token is used to authenticate GitHub operations and API requests.

Types:
- Fine-grained personal access tokens.
- Classic personal access tokens.

Best practices:
- Use minimum required permissions.
- Set expiration dates.
- Avoid storing tokens in source code.
- Rotate tokens when required.
- Revoke compromised tokens.
- Follow organization policies.

Example HTTPS clone:

```bash
git clone https://github.com/org/project.git
```

When prompted for credentials, use the authorized token instead of your GitHub password. Prefer a credential manager rather than putting tokens directly into commands or remote URLs.

## 5.5 GitHub SSO

Organizations may enforce SAML Single Sign-On (SSO).

If SSO is enabled:
- Authenticate through the organization's identity provider.
- Authorize supported PATs or SSH keys for organization access when required.
- Ensure the account is a member of the organization.
- Check organization access policies.

An SSH key or token can be valid but still lack authorization to access an SSO-protected organization.

---

# 6. Git and GitHub Troubleshooting

## 6.1 Push Rejected – Non-Fast-Forward

Error:

```text
! [rejected] main -> main (non-fast-forward)
```

Reason: The remote branch contains commits that your local branch does not have.

Resolution:

```bash
git fetch origin
git pull --rebase origin main
git push origin main
```

If conflicts occur, resolve them before continuing.

Avoid force pushing to shared branches.

## 6.2 Merge Conflict

Error:

```text
CONFLICT (content): Merge conflict in app.py
```

Resolution:

```bash
git status
```

Open the file, resolve the conflict, then:

```bash
git add app.py
git commit
```

For rebase:

```bash
git add app.py
git rebase --continue
```

## 6.3 Accidentally Committed Secrets

Example: AWS access keys or database passwords committed to GitHub.

Immediate actions:

1. Revoke or rotate the exposed credential immediately.
2. Identify the affected repositories, branches and commits.
3. Review access logs and usage for suspicious activity.
4. Remove the secret from current code.
5. Clean Git history if necessary.
6. Coordinate with repository administrators.
7. Enable secret scanning and prevention controls.

**Important:** Deleting a secret from the latest commit does not remove it from Git history. History cleanup also does not replace credential rotation.

## 6.4 Deleted Branch Recovery

If a branch was deleted locally:

```bash
git reflog
git branch recovery-branch <commit-id>
```

If the branch exists remotely:

```bash
git fetch origin
git switch -c feature/login origin/feature/login
```

If the remote branch was deleted, recovery may be possible using a local clone, reflog or another developer's clone.

## 6.5 Large File Rejected

Possible error:

```text
File exceeds GitHub's file size limit
```

Resolution:
- Remove unnecessary large files.
- Use Git LFS for supported large files.
- If already committed, remove the file from history using appropriate history-rewriting tools.
- Coordinate force pushes if shared history must be rewritten.

Example:

```bash
git lfs install
git lfs track "*.zip"
```

Do not assume deleting the file from the latest commit removes it from earlier commits.

## 6.6 Permission Denied

Example:

```text
Permission denied (publickey).
```

Check:

```bash
ssh -T git@github.com
ssh-add -l
```

Verify:
- Correct SSH key.
- Public key added to GitHub.
- SSH agent has loaded the key.
- User has repository access.
- Organization SSO authorization is complete if required.

## 6.7 Authentication Failure

Possible causes:
- Expired PAT.
- Incorrect credentials.
- Missing token permissions.
- SSO authorization missing.
- Organization access revoked.
- Credential manager using an outdated token.

Resolution:
1. Verify account access.
2. Check token expiration and scopes.
3. Check organization SSO authorization.
4. Update stored credentials.
5. Retry the Git operation.

## 6.8 Accidentally Committed to the Wrong Branch

If the commit has not been pushed:

```bash
# Save the current commit on the correct branch
git branch feature/correct-branch

# Switch to the original branch
git switch main

# Remove the unintended local commit
git reset --hard HEAD~1
```

The `--hard` command is destructive to tracked working-tree changes. Check `git status` first and make sure the commit is preserved on the new branch.

If already pushed to a shared branch, coordinate with the team and prefer `git revert` rather than rewriting shared history.

## 6.9 Repository Migration Failure

Common causes:
- Missing destination permissions.
- Organization SSO restrictions.
- Invalid authentication.
- Large files.
- Git LFS objects not migrated.
- Network interruptions.
- Repository already exists with conflicting references.

Troubleshooting:

```bash
git remote -v
git ls-remote origin
git count-objects -vH
git branch -a
git tag
```

Validate each repository independently and record success/failure counts during bulk migration.

---

# 7. Git and GitHub Interview Questions with Answers

## Basic Git Questions

**1. What is Git?**

Git is a distributed version control system used to track changes in source code, maintain branches and support collaboration.

**2. What is GitHub?**

GitHub is a cloud-based platform for hosting Git repositories and managing collaboration through pull requests, issues, code reviews and automation.

**3. What is the difference between Git and GitHub?**

Git is the version control tool. GitHub is a hosting and collaboration platform built around Git.

**4. What are the three main areas in Git?**

Working directory, staging area and local repository.

**5. What is a commit?**

A commit is a recorded snapshot of staged changes in the repository, with metadata such as author, message and parent commit references.

**6. What is a branch?**

A branch is a movable reference to a commit that allows independent development.

**7. What is HEAD?**

HEAD identifies the current checkout location, usually the current branch's latest commit.

**8. What is `.gitignore`?**

It specifies untracked files and directories Git should ignore.

**9. What is the difference between `git clone` and `git init`?**

`git init` creates a new local repository. `git clone` copies an existing repository.

**10. What is the difference between `git fetch` and `git pull`?**

Fetch downloads remote changes without integrating them. Pull downloads and integrates remote changes.

## Intermediate Git Questions

**11. What is the difference between merge and rebase?**

Merge combines branch histories. Rebase replays commits on another base and creates new commit IDs.

**12. What is the difference between reset and revert?**

Reset moves a branch reference and can rewrite local history. Revert creates a new commit that reverses earlier changes.

**13. What are soft, mixed and hard reset?**

- Soft: moves HEAD and keeps changes staged.
- Mixed: moves HEAD and unstages changes.
- Hard: moves HEAD and discards tracked working-tree and staging changes.

**14. What is cherry-pick?**

Cherry-pick applies a selected commit from another branch to the current branch.

**15. What is Git stash?**

Stash temporarily stores working changes so we can switch branches without committing unfinished work.

**16. What is a merge conflict?**

A merge conflict occurs when Git cannot automatically combine changes from different branches.

**17. What is detached HEAD?**

It means HEAD points directly to a commit rather than a branch.

**18. What is Git reflog?**

Reflog records recent movements of HEAD and branch references and helps recover lost local commits.

**19. What is interactive rebase?**

It allows us to reorder, squash, edit, reword or remove commits before sharing them.

**20. What is Git LFS?**

Git Large File Storage manages large files outside normal Git object storage.

**21. What is a Git submodule?**

A submodule includes another Git repository within a parent repository at a specific commit.

**22. What are Git hooks?**

Git hooks are scripts that run automatically before or after Git events.

**23. What is a Git tag?**

A tag marks a particular commit, commonly for software releases.

**24. What is a non-fast-forward push?**

It occurs when the remote branch has commits missing from the local branch, preventing a safe direct push.

**25. Why should we avoid force pushing to main?**

It can overwrite shared branch history and remove commits or disrupt other developers' work.

## GitHub and DevOps Questions

**26. How do developers collaborate using GitHub?**

They create feature branches, commit changes, push them, open pull requests, participate in code reviews and merge approved changes.

**27. What is a pull request?**

A pull request requests that changes from one branch be reviewed and merged into another branch.

**28. What is branch protection?**

Branch protection enforces rules such as mandatory reviews, passing status checks and restrictions on direct pushes.

**29. How do you secure a GitHub repository?**

Use least-privilege permissions, branch protection, secret scanning, dependency security, protected CI/CD secrets and mandatory code reviews.

**30. What is the difference between SSH and HTTPS?**

HTTPS commonly uses tokens or credential managers. SSH uses public/private key authentication.

**31. What is a PAT?**

A personal access token is an authentication token used for authorized GitHub access and API operations.

**32. What is GitHub SSO?**

SSO allows organization members to authenticate through a central identity provider and may require separate authorization of SSH keys or tokens.

**33. What happens if you commit an AWS key to GitHub?**

I would immediately revoke or rotate the key, investigate possible usage, remove the secret from the repository and history where necessary, and enable prevention controls.

**34. How do you migrate a Git repository?**

I use a mirror clone and push to the destination, then validate branches, tags, commit history, LFS objects, permissions and integrations.

**35. How do you maintain a clean Git history?**

Use meaningful commits, consistent messages, small pull requests and interactive rebase or squash where appropriate. Follow team conventions.

**36. What is the difference between GitFlow and trunk-based development?**

GitFlow uses multiple structured branches for development and releases. Trunk-based development integrates small changes frequently into a shared main branch.

**37. What is semantic versioning?**

A versioning convention using MAJOR.MINOR.PATCH to communicate breaking changes, new features and bug fixes.

**38. How can you recover a deleted branch?**

Use `git reflog` to locate its last commit and create a new branch from that commit, or fetch it from a remote if it still exists there.

---

# 8. Real-World Production and Troubleshooting Scenarios

## Scenario 1: Your Git push is rejected. What will you do?

**Problem:** Another developer pushed changes before you.

**Solution:**

```bash
git status
git fetch origin
git log --oneline --graph --all
git pull --rebase origin main
git push origin main
```

If conflicts occur, resolve them and continue the rebase.

## Scenario 2: You accidentally committed a password.

**Solution:**

1. Revoke or rotate the exposed credential immediately.
2. Identify all affected commits and repositories.
3. Investigate whether the credential was used.
4. Remove it from the code.
5. Rewrite history if needed.
6. Enable secret scanning and prevention controls.

**Interview point:** Credential rotation is more important than simply deleting the secret from the file.

## Scenario 3: Production deployment failed after a code merge.

**Solution:**

1. Identify the commit or PR that introduced the issue.
2. Check deployment logs and application logs.
3. Confirm the last known good version.
4. Revert the problematic commit if appropriate.
5. Redeploy the stable version.
6. Verify application health.
7. Perform root cause analysis.

Example:

```bash
git log --oneline
git revert <bad-commit-id>
git push origin main
```

Follow the team's release and approval process.

## Scenario 4: A developer accidentally deleted an important branch.

**Solution:**

```bash
git reflog
git branch recovery-branch <commit-id>
```

If another developer still has the branch, retrieve it from their clone or the remote if available.

## Scenario 5: You need to move a bug fix from develop to release.

**Solution:**

```bash
git switch release
git cherry-pick <bugfix-commit-id>
```

Run tests and validate before releasing.

## Scenario 6: A repository contains a large file and GitHub rejects the push.

**Solution:**

1. Identify the large file.
2. Check whether it needs to be version controlled.
3. Use Git LFS if appropriate.
4. Remove it from Git history if it was already committed.
5. Retry the push after verifying the changes.

## Scenario 7: SSH authentication fails.

**Solution:**

```bash
ssh-add -l
ssh -T git@github.com
```

Check SSH key registration, permissions, agent configuration and organization SSO authorization.

## Scenario 8: A developer pushed directly to main without approval.

**Solution:**

1. Inspect the commit.
2. Determine whether it is safe.
3. Run required tests.
4. Revert if necessary.
5. Enable branch protection.
6. Require pull requests and status checks.

## Scenario 9: A production hotfix must be deployed immediately.

**Solution:**

1. Create a hotfix branch from the production version.
2. Implement the minimal fix.
3. Run relevant tests.
4. Open an expedited pull request.
5. Obtain required approval.
6. Merge and deploy.
7. Apply the fix to the development branch as well.

Example:

```bash
git switch main
git switch -c hotfix/payment-failure
```

## Scenario 10: A repository migration reports 160 successes and 14 failures.

**Solution:**

1. Maintain a migration report for all repositories.
2. Identify the 14 failed repositories.
3. Categorize failures: authentication, SSO, permissions, size limits or network issues.
4. Retry after correcting the root cause.
5. Verify branches, tags and commit history.
6. Confirm destination access.
7. Record final success and failure counts.

**Interview example:** During a bulk migration, I would track each repository separately rather than assuming that a successful migration command means all repositories were migrated correctly.

## Scenario 11: A developer committed to the wrong branch.

**Solution:**

If the commit is local and not pushed, preserve it on the correct branch and remove it from the unintended branch. If already shared, coordinate with the team and use a safe corrective commit or revert.

## Scenario 12: Your pull request passes locally but fails GitHub Actions.

**Solution:**

1. Open the failed workflow run.
2. Identify the failing job and step.
3. Compare local and CI environments.
4. Check dependencies, secrets, permissions and environment variables.
5. Reproduce the failure locally where possible.
6. Fix the issue and push another commit.
7. Confirm the workflow passes before merging.

## Scenario 13: Someone force-pushed and removed commits from a shared branch.

**Solution:**

1. Stop additional pushes temporarily.
2. Identify the missing commits using reflog or another developer's clone.
3. Create a backup reference.
4. Coordinate recovery with repository administrators.
5. Restore the required commits carefully.
6. Verify the branch before resuming work.

## Scenario 14: GitHub Actions cannot access a private repository.

**Solution:**

Check:
- Workflow token permissions.
- Repository access.
- Organization policies.
- PAT or GitHub App permissions if used.
- SSO authorization where applicable.
- Cross-repository access configuration.

Use the minimum required permissions rather than granting broad access.

## Scenario 15: A developer accidentally deletes a local uncommitted file.

**Solution:**

Check whether it was tracked or staged:

```bash
git status
git restore <file>
```

For staged changes:

```bash
git restore --staged <file>
```

Important: `git restore` cannot recover arbitrary untracked files deleted from disk. Check backups or editor recovery if the file was never committed.

---

# 9. Git and GitHub Practical Exercises

Practise these exercises in your terminal. Use a separate practice repository rather than a production repository.

## Level 1 – Git Fundamentals

**Exercise 1: Create a repository**

```bash
mkdir git-practice
cd git-practice
git init
```

Tasks:
- Check Git status.
- Configure username and email.
- Create `README.md`.
- Add and commit it.
- Inspect commit history.

**Exercise 2: Practise staging**

1. Create three files.
2. Modify all three.
3. Stage only one file.
4. Commit it.
5. Stage the remaining files.
6. Compare staged and unstaged changes.

Commands:

```bash
git status
git add file1.txt
git diff
git diff --staged
```

**Exercise 3: Practise `.gitignore`**

1. Create `.env`.
2. Add `.env` to `.gitignore`.
3. Check Git status.
4. Verify the file is ignored.
5. Practise removing a previously tracked file from the index.

## Level 2 – Branching and Merging

**Exercise 4: Create multiple branches**

```bash
git switch -c feature/login
git switch -c feature/payment
git branch
```

Tasks:
- Add separate features.
- Commit changes.
- Merge both into main.
- Delete completed feature branches.

**Exercise 5: Create a merge conflict**

1. Create a file in main.
2. Create a feature branch.
3. Modify the same line in both branches.
4. Attempt to merge.
5. Resolve the conflict.
6. Complete the merge.

**Exercise 6: Practise stash**

1. Modify a file.
2. Stash the changes.
3. Create another branch.
4. Switch back.
5. Apply the stash.
6. Commit the changes.

## Level 3 – Advanced Git

**Exercise 7: Reset and revert**

Practise:

```bash
git reset --soft HEAD~1
git reset --mixed HEAD~1
git revert HEAD
```

Use disposable commits and observe the differences.

**Exercise 8: Cherry-pick**

1. Create a feature branch.
2. Commit a bug fix.
3. Switch to another branch.
4. Cherry-pick the bug-fix commit.
5. Verify the result.

**Exercise 9: Interactive rebase**

```bash
git rebase -i HEAD~3
```

Tasks:
- Squash two commits.
- Reword a commit message.
- Inspect the updated history.

**Exercise 10: Recover a deleted branch**

1. Create a branch.
2. Make commits.
3. Delete the branch.
4. Use `git reflog`.
5. Recover the branch.

## Level 4 – GitHub Collaboration

**Exercise 11: Create a GitHub repository**

1. Create a repository on GitHub.
2. Connect your local repository.
3. Push the main branch.
4. Clone it into another directory.
5. Make changes and push them.

**Exercise 12: Pull request workflow**

1. Create a feature branch.
2. Make changes.
3. Push to GitHub.
4. Open a pull request.
5. Add a description.
6. Review changes.
7. Merge the PR.

**Exercise 13: Branch protection**

Configure:
- Pull request requirement.
- Required approval.
- Required CI status check.
- Restricted direct pushes.

Use a repository where you have the necessary administrative access.

**Exercise 14: SSH authentication**

1. Generate an SSH key.
2. Add the public key to GitHub.
3. Test SSH authentication.
4. Clone a repository using SSH.
5. Push a test commit.

## Level 5 – DevOps and Production Scenarios

**Exercise 15: Repository migration**

Practise migrating a test repository using:

```bash
git clone --mirror <source-url>
cd <repository>.git
git remote set-url origin <destination-url>
git push --mirror
```

Verify:
- Branches.
- Tags.
- Commit history.
- Repository access.

**Exercise 16: Simulate a production hotfix**

1. Create a main branch.
2. Create a development branch.
3. Introduce a simulated bug.
4. Create a hotfix branch from main.
5. Apply a fix.
6. Merge the fix into main.
7. Apply the fix to develop.
8. Tag the release.

**Exercise 17: Secret protection**

1. Create a dummy `.env` file containing fake credentials.
2. Configure `.gitignore`.
3. Practise secret scanning in a test repository.
4. Learn how to revoke a test token.
5. Practise removing a dummy secret from history.

Never use real AWS credentials or production secrets in this exercise.

**Exercise 18: Repository recovery**

Simulate:
- Accidental reset.
- Deleted branch.
- Incorrect commit.
- Merge conflict.
- Wrong branch commit.

Recover using reflog, branch creation, revert and other appropriate commands.

---

# 10. GitHub Actions – Git Knowledge for DevOps Interviews

Git and GitHub are important foundations for CI/CD.

A typical DevOps workflow:

```text
Developer
   |
   v
Git Feature Branch
   |
   v
Pull Request
   |
   v
Code Review
   |
   v
Merge into Main
   |
   v
GitHub Actions / Jenkins
   |
   v
Build and Test
   |
   v
Security Scan
   |
   v
Docker Build
   |
   v
Container Registry
   |
   v
Deployment
```

Important Git-related CI/CD concepts:

- Webhooks trigger pipelines after repository events.
- Branch filters decide which branches trigger workflows.
- Pull request checks validate code before merging.
- Tags can trigger release pipelines.
- Secrets store credentials for workflows.
- Commit IDs help identify the exact code deployed.
- Rollback can use a previous stable release or image.

### Interview questions

**1. How does Git integrate with Jenkins?**

Jenkins can monitor a Git repository through webhooks or polling. When a developer pushes changes or opens a pull request, Jenkins can trigger a pipeline to checkout the code, build, test, scan and deploy it.

**2. How does Git integrate with GitHub Actions?**

GitHub Actions workflows are defined in `.github/workflows/` and can run on events such as push, pull request, schedule or manual trigger.

**3. Why should we use commit IDs in deployments?**

A commit ID identifies the exact source code version used to build an artifact. It helps with traceability, debugging, auditing and rollback.

**4. Why should production deployments happen through pull requests?**

Pull requests provide code review, approval, automated validation and an auditable record before production changes are released.

**5. How do you prevent secrets from entering Git?**

Use `.gitignore` for local secret files, secret scanning and push protection, pre-commit checks, secure CI/CD secret storage and least-privilege credentials. Never rely on `.gitignore` alone.

---

# 11. Essential Git Command Cheat Sheet

| Requirement | Command |
|---|---|
| Initialize repository | `git init` |
| Clone repository | `git clone <url>` |
| Check status | `git status` |
| Stage files | `git add .` |
| Commit changes | `git commit -m "message"` |
| Push changes | `git push origin main` |
| Download updates | `git fetch origin` |
| Pull updates | `git pull origin main` |
| List branches | `git branch -a` |
| Create branch | `git switch -c feature/name` |
| Switch branch | `git switch main` |
| Merge branch | `git merge feature/name` |
| Rebase branch | `git rebase main` |
| View history | `git log --oneline` |
| View differences | `git diff` |
| Stash changes | `git stash` |
| Apply stash | `git stash pop` |
| Undo local commit | `git reset --soft HEAD~1` |
| Reverse commit | `git revert <commit>` |
| Apply specific commit | `git cherry-pick <commit>` |
| List tags | `git tag` |
| Create tag | `git tag -a v1.0.0 -m "Release"` |
| View remotes | `git remote -v` |
| Recover commits | `git reflog` |
| Preview clean | `git clean -n` |
| Delete untracked files | `git clean -f` |
| Check SSH access | `ssh -T git@github.com` |

---

# 12. Interview Preparation – Must-Know Topics

Prioritize these topics before your interview:

| Priority | Topic | Expected understanding |
|---|---|---|
| P1 | Git architecture | Working directory, staging, repository |
| P1 | Essential commands | Init, clone, add, commit, push, pull |
| P1 | Branching | Create, switch, merge, delete |
| P1 | Merge conflicts | Identify and resolve |
| P1 | Fetch vs pull | Explain the difference |
| P1 | Merge vs rebase | Explain with practical examples |
| P1 | Reset vs revert | Understand safe rollback |
| P1 | Stash | Temporarily save unfinished work |
| P1 | GitHub PRs | Collaboration workflow |
| P1 | SSH and HTTPS | Authentication |
| P1 | Secret management | Prevent and respond to leaks |
| P1 | Push rejection | Troubleshooting |
| P2 | Cherry-pick | Apply selected commits |
| P2 | Reflog | Recover deleted or lost commits |
| P2 | Interactive rebase | Clean commit history |
| P2 | Git hooks | Automate checks |
| P2 | Git LFS | Manage large files |
| P2 | Git submodules | Manage dependencies |
| P2 | Repository migration | Mirror clone and validation |
| P2 | GitHub permissions | Organization security |
| P2 | GitHub Actions | Connect Git to CI/CD |

---

# 13. How to Answer Git Troubleshooting Questions in Interviews

Use this structure:

1. **Identify:** Understand the error and affected branch or repository.
2. **Investigate:** Check status, logs, remotes and permissions.
3. **Isolate:** Find the actual cause.
4. **Resolve:** Use the safest Git command or repository setting.
5. **Validate:** Confirm the expected branch, commit history and working tree.
6. **Prevent:** Add branch protection, automation or documentation if appropriate.

Example: If asked how you would handle a failed Git push:

"I would first check the Git status and remote configuration. Then I would fetch the latest remote changes and inspect the commit history. If the issue is a non-fast-forward rejection, I would integrate the remote changes using a merge or rebase based on the team's workflow, resolve any conflicts, run the required tests and push again. I would avoid force pushing to shared branches."

---

# 14. Final Self-Assessment Checklist

Use this checklist after completing the exercises.

## Fundamentals

- [ ] Explain Git and GitHub.
- [ ] Explain Git architecture.
- [ ] Understand Git objects.
- [ ] Configure Git.
- [ ] Use `.gitignore`.

## Commands

- [ ] Initialize and clone repositories.
- [ ] Stage and commit changes.
- [ ] Push, pull and fetch.
- [ ] Create and switch branches.
- [ ] Merge and rebase.
- [ ] Use log, show and diff.
- [ ] Use stash, reset and revert.
- [ ] Use cherry-pick and tags.
- [ ] Recover commits using reflog.

## Collaboration

- [ ] Explain GitFlow.
- [ ] Explain trunk-based development.
- [ ] Create and review pull requests.
- [ ] Resolve merge conflicts.
- [ ] Explain branch protection.
- [ ] Follow commit message standards.

## Advanced Git

- [ ] Explain interactive rebase.
- [ ] Understand detached HEAD.
- [ ] Configure Git hooks.
- [ ] Understand Git LFS and submodules.
- [ ] Perform repository migration.
- [ ] Recover deleted branches.

## GitHub Security

- [ ] Configure SSH authentication.
- [ ] Understand HTTPS authentication.
- [ ] Understand PATs.
- [ ] Explain GitHub SSO.
- [ ] Understand organization permissions.
- [ ] Handle accidentally committed secrets.

## Production Troubleshooting

- [ ] Resolve non-fast-forward push errors.
- [ ] Resolve merge conflicts.
- [ ] Recover deleted branches.
- [ ] Handle large-file rejection.
- [ ] Troubleshoot authentication failures.
- [ ] Correct wrong-branch commits.
- [ ] Explain repository migration failures.

---

# 15. Suggested GitHub Documentation Structure

After completing your practice, organize your notes and lab exercises like this:

```text
cloud-devops-sre-interview-preparation/
│
├── 01-linux/
│   ├── linux-notes.md
│   ├── linux-commands.md
│   └── troubleshooting-scenarios.md
│
├── 02-networking/
│   ├── networking-notes.md
│   ├── networking-commands.md
│   └── troubleshooting-scenarios.md
│
├── 03-git-and-github/
│   ├── git-and-github-notes.md
│   ├── git-command-cheatsheet.md
│   ├── branching-and-merging.md
│   ├── github-security.md
│   ├── troubleshooting-scenarios.md
│   └── hands-on-exercises.md
│
└── README.md
```

## Recommended Practice Approach

For each Git topic:

1. Read the concept.
2. Execute the commands in your terminal.
3. Create a small example repository.
4. Break something intentionally.
5. Troubleshoot and recover it.
6. Document the problem, commands, resolution and prevention.
7. Practise explaining the solution without looking at your notes.

**Interview readiness goal:** You should be able to create a repository, manage branches, resolve conflicts, recover commits, collaborate through pull requests, secure GitHub access and troubleshoot common Git failures independently.

**Remember:** For a DevOps or SRE interview, knowing Git commands is not enough. You should be able to explain how Git fits into CI/CD, production releases, rollback, security and team collaboration.