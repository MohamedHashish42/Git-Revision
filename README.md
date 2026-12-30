
<h2 dir="rtl" align="center">
بسم الله الرحمن الرحيم
</h2>

# Git Revision

This revision provides a concise overview of Git, covering fundamental concepts, essential commands, branching, remote repositories, GitHub, and advanced workflows. It also includes practical examples, comparisons, and best practices for using Git in real-world software development.

It is intended for developers, software engineers, and anyone who wants to understand and use Git effectively.

**Revision Content**

- [1. Getting Started](#1-getting-started)
- [2. Git Basics](#2-git-basics)
- [3. Git Branching](#3-git-branching)
- [4. Git on the Server](#4-git-on-the-server)
- [5. GitHub](#5-github)
- [6. Git Tools](#6-git-tools)
- [7. Customizing Git](#7-customizing-git)
- [8. Git Workflows](#8-git-workflows)
- [9. Git Best Practices](#9-git-best-practices)
- [10. Git Comparisons](#10-git-comparisons)
- [11. Useful Git Extensions in VS Code](#11-useful-git-extensions-in-vs-code)
- [12. References](#12-references)



## 1. Getting Started

### Important Definitions

- **Version Control:** A system that records changes to files over time, allowing you to review or restore previous versions.
- **Distributed Version Control System (DVCS):** A version control system where every user has a complete copy of the repository, including its history.
- **Git:** A distributed version control system used to track changes in files and coordinate development between multiple developers.
- **Repository:** A collection of files and directories tracked by Git, along with their version history.
- **Working Directory:** The directory on your local machine where you modify files in a Git repository.

### Important Points

- Git is a **distributed version control system** designed for speed, data integrity, and support for non-linear development.
- Git stores project data as **snapshots** of the repository rather than storing only file differences.
- Git tracks changes through **commits**, allowing developers to review and restore previous versions.
- Git supports both command-line and graphical user interfaces.
- Git can be used locally without requiring a remote server.
- A Git repository contains a hidden `.git` directory that stores repository metadata, configuration, and version history.

💡 Remember: Git is not the same as GitHub. Git is a version control system, while GitHub is a platform for hosting and collaborating on Git repositories.

### Commands

| Command | Description |
|---|---|
| `git --version` | Displays the installed Git version. |
| `git init` | Initializes a new Git repository. |
| `git clone [url]` | Clones an existing repository to your local machine. |
| `git config --global user.name "Your Name"` | Sets your global Git username. |
| `git config --global user.email "email@example.com"` | Sets your global Git email. |
| `git config --list` | Displays Git configuration settings. |
| `git help [command]` | Displays help documentation for a Git command. |


## 2. Git Basics

### Important Definitions

- **Commit:** A snapshot of the repository at a particular point in time.
- **Commit Hash:** An identifier generated from a commit's contents and metadata. Git commonly uses SHA-1, but SHA-256 repositories are also supported.
- **Staging Area (Index):** An intermediate area where you prepare changes before committing them.
- **Tracked Files:** Files that Git already knows about.
- **Untracked Files:** Files that exist in the working directory but are not currently tracked by Git.
- **Remote Repository:** A repository hosted on another machine or server that developers can exchange changes with.
- **`.gitignore`:** A file that specifies intentionally untracked files and directories that Git should ignore.

### Important Points

- Git has three main file states:
  - **Modified:** A tracked file has been changed in the working directory.
  - **Staged:** Changes have been added to the staging area and are ready to be committed.
  - **Committed:** Changes have been saved in the local repository.
- The Three Main Areas of Git:
  - **Working Directory:** Contains the files you are currently modifying.
  - **Staging Area:** Contains the changes selected for the next commit.
  - **Local Repository:** Stores committed snapshots and their history.
- A commit records the staged changes, not every change currently present in the working directory.
- Git uses the `.gitignore` file to prevent specified untracked files from being added accidentally.
- Adding a file to `.gitignore` does not automatically stop tracking it if it was already tracked.  
 To stop tracking it while keeping the file locally:
  ```bash
   git rm --cached [file]
  ```




### Basic Workflow

1. Modify files in the Working Directory.
2. Use `git add` to stage the changes.
3. Use `git commit` to save the staged changes in the Local Repository.

### Commands

| Command | Description |
|---|---|
| `git status` | Displays the current state of the working directory and staging area. |
| `git add [file]` | Adds a specific file to the staging area. |
| `git add .` | Stages changes under the current directory. |
| `git add -A` | Stages all changes across the repository. |
| `git restore [file]` | Discards unstaged changes in a tracked file. |
| `git restore --staged [file]` | Removes a file from the staging area without discarding its working directory changes. |
| `git commit -m "message"` | Creates a commit with the staged changes. |
| `git commit --amend` |  Modifies the most recent commit by updating its message or including new changes. |
| `git log` | Displays the commit history. |
| `git log --oneline` | Displays commits in a condensed format. |
| `git log -[number]` | Displays a limited number of commits. |
| `git diff` | Displays unstaged changes. |
| `git diff --staged` | Displays staged changes. |
| `git rm [file]` | Removes a tracked file and stages its removal. |
| `git mv [old] [new]` | Renames or moves a tracked file and stages the change. |


## 3. Git Branching

### Important Definitions

- **Branch:** A movable pointer to a commit that represents a separate line of development.
- **HEAD:** A reference that indicates the currently checked-out commit, usually through the current branch.
- **Detached HEAD:** A state where HEAD points directly to a commit instead of pointing to a branch.
- **Merge:** The process of integrating changes from one branch into another.
- **Merge Conflict:** A situation where Git cannot automatically reconcile changes during a merge or another integration operation.
- **Rebase:** An operation that reapplies commits onto another base commit, creating new commit identities.

### Important Points

- Branching allows developers to work on different features or bug fixes independently.
- Branches are lightweight in Git because they are simply references to commits.
- The default branch is commonly named `main`.
- A merge integrates changes from another branch into the current branch.
- A rebase moves or reapplies commits onto a different base, resulting in a rewritten commit history.
- Rebasing changes commit hashes and should be used carefully with shared branches.
- Merge conflicts must be resolved manually when Git cannot determine the intended result.

### Commands

| Command | Description |
|---|---|
| `git branch` | Lists local branches. |
| `git branch -r` | Lists remote-tracking branches. |
| `git branch -a` | Lists local and remote-tracking branches. |
| `git branch [name]` | Creates a new branch. |
| `git branch -d [name]` | 	Deletes a branch if its commits have been merged into the current branch. |
| `git branch -D [name]` | Forces deletion of a local branch. |
| `git branch -m [new-name]` | Renames the current branch. |
| `git switch [name]` | Switches to an existing branch (`git checkout [name]` is the older alternative). |
| `git switch -c [name]` | Creates a new branch and switches to it (`git checkout -b [name]` is the older alternative). |
| `git merge [branch]` | Merges the specified branch into the current branch. |
| `git merge --no-ff [branch]` | Creates a merge commit even when a fast-forward merge is possible. |
| `git branch --merged` | Lists branches already merged into the current branch. |
| `git rebase [branch]` | Rebases the current branch onto the specified branch. |
| `git rebase --continue` | Continues the paused rebase after resolving conflicts and staging changes (no manual commit needed). | 
| `git rebase --abort` | Aborts the paused rebase (e.g., due to conflicts) and restores the branch to its original state before the rebase started. |

### Git Tags

**Tag:** A reference used to mark a specific commit, commonly for identifying releases or important milestones.

Git supports two main types of tags:

- **Annotated Tags:** Full Git objects containing metadata such as the tagger, date, message, and optional GPG signature.
- **Lightweight Tags:** Simple references pointing directly to a commit.

**Commands:**

| Command | Description |
|---|---|
| `git tag` | Lists existing tags. |
| `git tag [name]` | Creates a lightweight tag. |
| `git tag -a [name] -m "message"` | Creates an annotated tag. |
| `git tag -a [name] [commit] -m "message"` | Creates an annotated tag for a specific commit. |
| `git show [tag]` | Displays information about a tag and its target. |
| `git tag -d [name]` | Deletes a local tag. |
| `git push [remote] [tag]` | Pushes a specific tag to a remote repository. |
| `git push --tags` | Pushes all local tags to a remote repository. |



## 4. Git on the Server

### Important Definitions

- **Remote Repository:** A repository hosted on another machine or server that developers use to exchange changes.
- **Remote Name:** A short name used to identify a remote repository. `origin` is the conventional default name.
- **Upstream Branch:** The remote branch that a local branch tracks by default. It tells Git which remote branch to use when pulling or pushing changes.  
  **Example:**  
  - Local branch: `main ` 
  - Upstream branch: `origin/main` 
  This means your local main branch tracks the remote main branch on origin.  
  **In simple terms:** The upstream branch is the remote branch that your local branch follows by default.  

### Important Points

- Git is distributed, so developers can work with complete local repository copies.
- Remote repositories provide a shared location for exchanging changes.
- Git supports multiple communication protocols, including HTTPS and SSH.
- `git fetch` downloads remote updates without integrating them into the current local branch.
- `git pull` fetches remote updates and then integrates them into the current branch.
- `git push` sends local commits to a remote repository.

### Commands

| Command | Description |
|---|---|
| `git remote` | Lists configured remote names. |
| `git remote -v` | Lists remote names and their URLs. |
| `git branch -vv` | Displays local branches and their upstream tracking information. |
| `git fetch [remote]` | Downloads updates from a remote repository without integrating them into the current branch. |
| `git pull [remote] [branch]` | Fetches and integrates changes from a remote branch. |
| `git push [remote] [branch]` | Pushes the local branch to the remote repository. |
| `git push -u [remote] [branch]` | Pushes a branch and sets its upstream tracking branch. |
| `git push [remote] --delete [branch]` | Deletes a branch from the remote repository. |
| `git push --tags` | Pushes all local tags to the remote repository. |



## 5. GitHub

### Important Definitions

- **GitHub:** A cloud-based platform for hosting Git repositories and supporting collaborative software development.
- **Fork:** A copy of another user's repository under your own GitHub account or organization.
- **Clone:** Creating a local copy of an existing Git repository.
- **Pull Request (PR):** A GitHub feature used to propose changes and request that they be reviewed and merged into another branch.
- **Issue:** A GitHub feature used to track bugs, tasks, questions, and feature requests.
- **Code Review:** The process of examining code changes to identify problems and improve code quality.
- **GitHub Actions:** A GitHub automation platform used to build, test, and deploy software through workflows.

### Important Points

- **Git is a version control system**, while **GitHub is a platform** that hosts Git repositories.
- GitHub provides collaboration features such as pull requests, issues, discussions, and code reviews.
- Pull requests allow developers to review proposed changes before merging them.
- A fork creates a separate repository under another account, while a clone creates a local copy on your machine.
- GitHub supports different pull request merge strategies, including merge commits, squash merges, and rebase merges.
- GitHub supports automated workflows through GitHub Actions.


### Common Pull Request Workflow

1. Fork or clone the repository.
2. Create a new branch for your changes.
3. Make changes and commit them.
4. Push the branch to the remote repository.
5. Open a Pull Request on GitHub.
6. Review and discuss the proposed changes.
7. Merge the Pull Request after approval.

### Commands

| Command | Description |
|---|---|
| `git clone [url]` | Clones a GitHub repository locally. |
| `git remote add origin [url]` | Adds a GitHub repository as a remote named `origin`. |
| `git push -u origin [branch]` | Pushes a branch and sets its upstream branch. |
| `git pull origin [branch]` | Fetches and integrates changes from the specified GitHub branch. |
| `git push origin [branch]` | Pushes local commits to the specified GitHub branch. |
| `git push origin --delete [branch]` | Deletes a remote branch on GitHub. |



## 6. Git Tools

### Important Definitions

- **Stash:** A Git feature that temporarily stores uncommitted changes so you can work on something else.
- **Cherry-pick:** An operation that applies the changes introduced by a specific commit onto the current branch.
- **Reflog:** A record of updates to local Git references, useful for recovering previous branch or HEAD positions.
- **Blame:** A Git command that shows the commit and author associated with each line of a file.
- **Bisect:** A Git tool that uses binary search to identify the commit that introduced a bug.
- **Clean:** A Git command used to remove untracked files and directories from the working directory.

### Important Points

- Git provides tools to inspect changes, investigate history, recover previous states, and manage uncommitted work.
- `git stash` temporarily saves changes without creating a commit.
- `git revert` creates a new commit that reverses the changes introduced by an earlier commit.
- `git reset` moves the current branch reference and can modify the staging area and working directory depending on the selected mode.
- `git reflog` can help recover commits or branch positions that are no longer reachable through normal branch references.
- `git bisect` helps locate problematic commits by testing revisions between a known good and bad commit.

### Commands

| Command | Description |
|---|---|
| `git show [commit]` | Displays details and changes associated with a commit. |
| `git blame [file]` | Shows the commit and author associated with each line of a file. |
| `git grep [text]` | Searches for text within tracked files. |
| `git reflog` | Displays the history of updates to local references. |
| `git stash` | Temporarily stores working directory and staging area changes. |
|<br>|
| `git stash list` | Lists saved stashes. |
| `git stash apply` | Applies the most recent stash without removing it. |
| `git stash apply stash@{n}` | Applies a specific stash. |
| `git stash pop` | Applies the most recent stash and removes it from the stash list if successfully applied. |
| `git stash drop` | Removes the most recent stash. |
| `git stash clear` | Removes all stashes. |
|<br>|
| `git cherry-pick [commit]` | Applies changes from a specific commit to the current branch. |
| `git cherry-pick --continue` | Continues a cherry-pick after resolving conflicts. |
| `git cherry-pick --abort` | Cancels the current cherry-pick operation. |
| `git cherry-pick --skip` | Skips the current commit during a cherry-pick sequence. |
|<br>|
| `git revert [commit]` | Creates a new commit that reverses the changes introduced by a specified commit. |
|<br>|
| `git reset [file]` | Unstages a file while keeping its working directory changes. |
| `git reset --soft [commit]` | Moves HEAD to the specified commit while keeping changes staged. |
| `git reset --mixed [commit]` | Moves HEAD and resets the staging area while keeping working directory changes. |
| `git reset --hard [commit]` | Moves HEAD and resets both the staging area and working directory. |
|<br>|
| `git clean -n` | Previews untracked files that would be removed. |
| `git clean -f` | Removes untracked files. |
| `git clean -fd` | Removes untracked files and directories. |
|<br>|
| `git bisect start` | Starts a binary search to identify a problematic commit. |
| `git bisect bad` | Marks the current commit as containing the bug. |
| `git bisect good [commit]` | Marks a known good commit. |
| `git bisect reset` | Ends the bisect session and returns to the original branch position. |

**Important Notes:**

- `git reset --hard` can permanently discard uncommitted changes.
- `git clean -f` can permanently delete untracked files.
- Always review the changes before using destructive commands.
- `git revert` is generally safer than rewriting shared commit history when undoing changes that have already been shared.


## 7. Customizing Git

### Important Definitions

- **Git Configuration:** Settings that control Git behavior, such as usernames, editors, aliases, and output preferences.
- **Git Alias:** A custom shortcut for an existing Git command.
- **Git Hook:** A script that Git can execute automatically when specific repository events occur.

### Important Points

- Git can be customized through configuration files and command-line settings.
- Git supports three main configuration scopes:
  - **System:** Applies to all users on the system.
  - **Global:** Applies to the current operating system user.
  - **Local:** Applies only to the current repository.
- Local configuration takes precedence over global and system configuration for the same setting.
- Git aliases help simplify frequently used commands.
- Git hooks can automate tasks such as validation, formatting, and testing.

### Commands

| Command | Description |
|---|---|
| `git config --list` | Displays configuration settings. |
| `git config --system --list` | Displays system-level settings. |
| `git config --global --list` | Displays global settings. |
| `git config --local --list` | Displays repository-level settings. |
| `git config --global core.editor "code --wait"` | Sets VS Code as the default Git editor. |
| `git config --global color.ui auto` | Enables automatic colored Git output. |
| `git config --global alias.ci commit` | Creates an alias for the commit command. |
| `git config --global alias.st status` | Creates an alias for the status command. |
| `git config --global --unset alias.ci` | Removes a global alias. |

### Git Hooks

Git hooks are scripts stored in the repository's `.git/hooks` directory.

Common hooks include:

- **pre-commit:** Runs before a commit is created.
- **commit-msg:** Validates or modifies the commit message.
- **post-commit:** Runs after a commit is created.
- **pre-push:** Runs before pushing changes to a remote repository.


## 8. Git Workflows

### Important Definitions

- **Git Workflow:** A defined approach for organizing branches, commits, and collaboration within a development team.
- **Feature Branch Workflow:** A workflow where each feature or bug fix is developed in a separate branch.
- **Gitflow Workflow:** A branching model that uses dedicated branches for features, releases, and production changes.
- **Trunk-Based Development:** A development approach where developers integrate small changes frequently into a shared main branch or short-lived branches.

### Common Git Workflows

#### 1. Feature Branch Workflow

Isolates each task in its own branch and gates merges on Pull Request review:

* Developers create separate branches for individual features or bug fixes instead of committing directly to the main branch.
* Changes are reviewed and discussed through Pull Requests before merging.
* Approved changes are merged into the main branch.
* Best suited for teams that rely on formal code reviews and Pull Requests.

---

#### 2. Gitflow Workflow

Coordinates parallel development, release staging, and production hotfixes across distinct branch roles:

Gitflow uses multiple branch types:

* `main`: Stores production-ready code.
* `develop`: Contains integrated development changes queued for upcoming releases.
* `feature/*`: Used to develop new features (typically branched from and merged back into `develop`).
* `release/*`: Used to stabilize, test, and prepare a release before merging into `main` and `develop`.
* `hotfix/*`: Used to patch urgent production issues directly from `main`.

---

#### 3. Trunk-Based Development

Keeps branches short-lived and integrates small changes continuously into a single main branch backed by automated checks:

* Developers integrate small changes frequently into the main branch rather than holding large changes on long-lived branches.
* Branches are typically short-lived (often lasting hours or a couple of days).
* Continuous integration runs automated builds and tests to detect problems early.
* Best suited for teams that prioritize frequent integration and automated testing.

---

#### Quick Distinction

* **Feature Branch:** One branch per task + **Pull Request** review + merge to main.
* **Gitflow:** Dedicated branches (`main`, `develop`, `feature/*`, `release/*`, `hotfix/*`) for staged releases and hotfixes.
* **Trunk-Based:** Short-lived branches + frequent small merges to the main branch + continuous integration.


### Important Points

- Different workflows suit different team sizes, release processes, and development requirements.
- Feature Branch Workflow is commonly used with Pull Requests.
- Gitflow provides a more structured branching model for release-based development.
- Trunk-Based Development emphasizes frequent integration and reducing long-lived branches.
- A team should choose a workflow that matches its development and deployment practices.



## 9. Git Best Practices

- **Write Meaningful Commit Messages:** Use clear and concise messages that describe the purpose of each commit.
- **Keep Commits Small and Focused:** Each commit should ideally represent one logical change.
- **Commit Early and Often:** Save meaningful progress frequently.
- **Use Meaningful Branch Names:** Choose descriptive names such as `feature/user-authentication` or `fix/login-error`.
- **Use Branches:** Isolate features and bug fixes from the main development branch.
- **Review Changes Before Committing:** Use `git diff` and `git diff --staged` to inspect changes.
- **Use `.gitignore` Properly:** Prevent unnecessary files and build outputs from being committed.
- **Never Commit Sensitive Information:** Avoid committing passwords, API keys, tokens, and other secrets.
- **Keep Your Branch Updated:** Integrate changes from the target branch regularly.
- **Use Pull Requests:** Review and discuss changes before merging them into shared branches.
- **Avoid Rewriting Shared Commit History:** Be careful when using `git reset` or `git rebase` on commits already shared with others.
- **Use Tags for Releases:** Mark important versions using descriptive tags.
- **Test Before Pushing:** Make sure your changes work before sharing them with the team.
- **Use Git Hooks When Appropriate:** Automate validation and quality checks.
- **Prefer Clear and Consistent Workflows:** Follow the team's agreed branching and collaboration practices.



## 10. Git Comparisons

### Git vs GitHub

| Aspect | Git | GitHub |
|---|---|---|
| Definition | Distributed version control system. | Cloud-based platform for hosting Git repositories. |
| Main Purpose | Tracks changes and manages version history. | Hosts repositories and supports collaboration. |
| Repository Hosting | Can work locally without a hosting service. | Provides remote repository hosting. |
| Pull Requests | Not provided by Git itself. | Provides Pull Requests for collaboration and code review. |
| Issue Tracking | Not provided by Git itself. | Provides Issues for tracking tasks and bugs. |
| Automation | Supports hooks and local automation. | Provides GitHub Actions for automated workflows. |
| Interface | Command-line and various GUI tools. | Web interface and GitHub Desktop. |

### Fork vs Clone

| Aspect | Fork | Clone |
|---|---|---|
| Purpose | Creates a separate repository under another account or organization. | Creates a local copy of a repository. |
| Location | Hosted on a Git hosting platform such as GitHub. | Stored on your local machine. |
| Common Usage | Contributing to repositories when you do not have direct write access. | Downloading a repository to work with it locally. |


### git push -u vs git push

| Aspect | `git push -u [remote] [branch]` | `git push [remote] [branch]` |
|---|---|---|
| Purpose | Pushes changes and sets the upstream tracking branch. | Pushes changes to the specified remote branch. |
| Upstream | Sets the upstream relationship. | Does not set the upstream relationship by itself. |
| Future Commands | Allows using `git push` and `git pull` without specifying the remote and branch when the configuration permits. | Usually requires specifying the remote and branch unless an upstream is already configured. |
| Common Usage | Commonly used when publishing a new local branch for the first time. | Commonly used after the upstream branch has already been configured. |

### git merge vs git merge --no-ff

| Aspect | `git merge [branch]` | `git merge --no-ff [branch]` |
|---|---|---|
| Merge Type | Performs a fast-forward merge when possible; otherwise creates a merge commit. | Always creates a merge commit. |
| Use Case | Suitable when a fast-forward merge is acceptable. | Useful when you want to preserve the fact that a branch was merged. |

### Merge vs Rebase

| Aspect | Merge | Rebase |
|---|---|---|
| Purpose | Integrates changes from another branch. | Reapplies commits onto a different base. |
| Commit History | Preserves existing commit identities and may create a merge commit. | Creates new commit identities for the reapplied commits. |
| History Structure | Can produce a non-linear history. | Usually produces a more linear history. |
| Shared Branches | Generally safe for integrating shared history. | Rewriting shared history can cause problems for other developers. |


### Annotated Tags vs Lightweight Tags

| Aspect | Annotated Tags | Lightweight Tags |
|---|---|---|
| Object Type | Full Git tag object. | Direct reference to a commit. |
| Metadata | Contains tagger information, date, message, and optional signature. | Does not contain additional tag metadata. |
| Use Case | Recommended for marking releases and important milestones. | Useful for temporary or simple references. |
| Creation Command | `git tag -a [name] -m "message"` | `git tag [name]` |

### git log vs git reflog

| Aspect | `git log` | `git reflog` |
|---|---|---|
| Purpose | Displays commit history reachable from specified references. | Displays updates to local Git references. |
| Information | Shows commits, authors, dates, and messages. | Shows previous positions of HEAD and other local references. |
| Recovery | Helps inspect reachable commits. | Helps locate previous commits or branch positions after resets or branch changes. |
| Common Commands | `git log --oneline --graph` | `git reflog --all` |







## 11. Useful Git Extensions in VS Code

- [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens) — Provides advanced Git history, code authorship, and repository insights.
- [Git Graph](https://marketplace.visualstudio.com/items?itemName=mhutchie.git-graph) — Visualizes branches, commits, and repository history.
- [Git History](https://marketplace.visualstudio.com/items?itemName=donjayamanne.githistory) — Provides tools for viewing file and commit history.


## 12. References
- [Pro Git Book](https://git-scm.com/book/en/v2)
- [Git cheat sheet (GitHub)](https://education.github.com/git-cheat-sheet-education.pdf)
- [Git cheat sheet (Atlassian)](https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet)
- [Git cheat sheet (GitLab)](https://about.gitlab.com/images/press/git-cheat-sheet.pdf)

### Learning & Productivity Tools
- [ChatGPT](https://chatgpt.com/) 