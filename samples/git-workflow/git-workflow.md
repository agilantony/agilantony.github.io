---
layout: default
title: "Git workflow"
category: "Git workflow"
user_story: "As a Technical writer at Red Hat, I want to know the Git workflow of the ODF documentation team."
contributed_to: "OpenShift Data Foundation documentation"
---

*Git workflow* &nbsp;|&nbsp; Contributed to: **OpenShift Data Foundation documentation**

> **User story.** As a Technical writer at Red Hat, I want to know the Git workflow of the ODF documentation team.

---

# Git Workflow

This guide covers common Git workflows for technical writers:

* **Use case 1:** Make content changes in a project repository and push to GitLab.
* **Use case 2:** Make additional changes after SME or QE feedback and push to GitLab.
* **Use case 3:** Merge verified changes into a `stage` branch for publishing.
* **Use case 4:** Cherry-pick commits across repositories (to `main`/`master` or `stage`), including resolving merge conflicts and aborting a rebase.

> **Tip:** Install a Git-aware prompt when working in the CLI so your active branch is always visible.

---

## Use Case 1: Make Changes and Push to GitLab

### Procedure

1. Open a terminal window.
2. Navigate into the project repository.
3. Create a topic branch and track the remote branch:

   a. Check out the base branch:

   ```
   git checkout master
   ```

   b. Create and switch to a topic branch:

   ```
   git checkout -b <topic_branch_name>
   ```

   c. Set the upstream tracking branch:

   ```
   git branch --set-upstream-to origin/master <topic_branch_name>
   ```

4. Confirm you are on the topic branch (the active branch is marked with `*`):

   ```
   git branch
   ```

5. Edit, save, and push your changes:

   a. Check working tree and staging status:

   ```
   git status
   ```

   b. Stage changes (all changes or specific files):

   ```
   git add .
   # Or for individual files:
   git add <file_name>
   ```

   c. Commit with a clear message prefixed by your Bugzilla or Jira ID:

   ```
   git commit -m "BZ#1983534 Fixing the typo in section 5.2 of the MCG guide"
   ```

   d. Push the topic branch:

   ```
   git push origin <topic_branch_name>
   ```

   > **Important:** Avoid merge commits in the project repository. Coordinate file edits with teammates to reduce merge conflicts.

6. Cherry-pick the commit to `master` and push:

   a. Check out `master`:

   ```
   git checkout master
   ```

   b. Find the commit hash:

   ```
   git log --oneline --no-merges <topic_branch_name> | grep "<commit_text>"
   ```

   c. Cherry-pick one or more commits (oldest to newest):

   ```
   git cherry-pick <commit_hash>
   # Multiple commits:
   git cherry-pick <hash_1> <hash_2> <hash_3>
   ```

   d. If a merge conflict occurs, resolve it, stage the files, and continue:

   ```
   git status
   git add .
   git cherry-pick --continue
   ```

   e. Push `master`:

   ```
   git push origin master
   ```

---

## Use Case 2: Update Content After SME or QE Feedback

### Prerequisites

* A topic branch already exists and tracks the remote branch.

### Procedure

1. Open a terminal window and navigate to the repository.
2. Check out your topic branch:

   ```
   git checkout <topic_branch_name>
   ```

3. Pull the latest changes:

   ```
   git pull
   ```

4. Make edits, check status, stage, and commit:

   ```
   git status
   git add .
   git commit -m "BZ#1983534 Fixing the typo in section 5.2 of the MCG guide"
   ```

5. Sync with the remote topic branch (resolve conflicts if any, then proceed to cherry-picking):

   ```
   git pull origin <topic_branch_name>
   git push origin <topic_branch_name>
   ```

6. Check out `master`, cherry-pick the new commit(s) in order from oldest to newest, and push:

   ```
   git checkout master
   git cherry-pick <commit_hash>
   git push origin master
   ```

7. Delete the topic branch locally and remotely once finished:

   ```
   git checkout master
   git branch -d <topic_branch_name>
   git push origin --delete <topic_branch_name>
   ```

---

## Use Case 3: Merge Verified Changes to the Stage Branch

### Prerequisites

* Targeted commits are already in `master` (or `main`).

### Procedure

1. Open a terminal window and navigate to the repository.
2. Check out the stage branch (for example, `4.7.z-stage`) and pull updates:

   ```
   git branch -a
   git checkout <stage_branch>
   git pull
   ```

3. Locate the commit hash(es) on `master`:

   ```
   git log --oneline --no-merges master | grep "BZ#1983534 Fixing the typo"
   ```

4. Cherry-pick the commit(s) in order from oldest to newest:

   ```
   git cherry-pick <commit_hash>
   ```

   If conflicts occur:

   ```
   git status
   git add .
   git cherry-pick --continue
   ```

5. Push the stage branch:

   ```
   git push origin <stage_branch>
   ```

---

## Use Case 4: Cherry-Pick Commits Between Repositories

Avoid cherry-picking between `main` and `stage` branches across repositories, or when repository structure has diverged significantly.

### Cherry-Picking to the Main Branch

1. Open a terminal and navigate to the target repository.
2. Check out `master` and pull latest changes:

   ```
   git checkout master
   git pull
   ```

3. Add or fetch the source repository remote:

   ```
   git remote add -f <repository_name> <ssh_link>
   # Or, if already added:
   git fetch <repository_name>
   ```

4. Find the commit hash from the source repository:

   ```
   git log --oneline --no-merges <repository_name>/master | grep "BZ#1983534 Fixing the typo"
   ```

5. Cherry-pick the commit(s) (oldest to newest), resolving any conflicts:

   ```
   git cherry-pick <commit_hash>
   # If conflicted:
   git status
   git add .
   git cherry-pick --continue
   ```

6. Push `master`:

   ```
   git push origin master
   ```

### Cherry-Picking to the Stage Branch

1. Open a terminal and navigate to the target repository.
2. Check out the target stage branch (for example, `4.8.z-stage`) and pull:

   ```
   git branch -a
   git checkout <stage_branch>
   git pull
   ```

3. Add or fetch the source repository remote:

   ```
   git remote add -f <repository_name> <ssh_link>
   # Or:
   git fetch <repository_name>
   ```

4. Find the commit hash on the source stage branch:

   ```
   git log --oneline --no-merges <repository_name>/<stage_branch> | grep "BZ#1983534 Fixing the typo"
   ```

5. Cherry-pick the commit(s), resolve conflicts if needed, and push:

   ```
   git cherry-pick <commit_hash>
   # If conflicted:
   git status
   git add .
   git cherry-pick --continue
   git push origin <stage_branch>
   ```

---

## Resolving Merge Conflicts

1. Identify conflicted files:

   ```
   git status
   ```

2. Resolve conflicts, stage files, and continue the rebase:

   ```
   git add .
   git rebase --continue
   git push origin <topic_branch_name>
   ```

3. Switch to `master`, pull, locate the commit hash, cherry-pick, and push:

   ```
   git checkout master
   git pull
   git log --oneline --no-merges <topic_branch_name> | grep "<commit_text>"
   git cherry-pick <commit_hash>
   git push origin master
   ```

## Aborting a Rebase During a Merge Conflict

1. Abort the rebase:

   ```
   git rebase --abort
   ```

2. Switch to `master`, pull, cherry-pick the desired commit(s) from the topic branch, and push:

   ```
   git checkout master
   git pull
   git cherry-pick <commit_hash>
   git push origin master
   ```


---

Originally written for Red Hat product documentation. Copyright Red Hat, Inc. Reproduced here as a writing sample.

[&larr; Back to Git workflow](./) &nbsp;|&nbsp; [All writing samples](../../)
