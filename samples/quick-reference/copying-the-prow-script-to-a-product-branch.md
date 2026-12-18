---
layout: default
title: "How to copy the Prow script from the main branch to a selected product branch"
category: "Quick reference guide"
user_story: "As a Technical writer at Red Hat, I want to know how to copy the Prow script from the main branch to a selected product branch in the OpenShift documentation repository."
contributed_to: "CCS team"
---

*Quick reference guide* &nbsp;|&nbsp; Contributed to: **CCS team**

> **User story.** As a Technical writer at Red Hat, I want to know how to copy the Prow script from the main branch to a selected product branch in the OpenShift documentation repository.

---

# Copying the Prow CI Script from the `main` Branch to a Selected Product Branch

This example shows how to copy the Prow CI smoke-test script from the `main` branch to the `rhacs-docs-main` branch.

## Procedure

1. Open your terminal window.

2. Navigate to an active project Git repository.

3. Check out the `main` branch:

   ```
   git checkout main
   
   ```

4. Fetch upstream changes and rebase against `upstream/main`:

   ```
   git fetch upstream && git rebase upstream/main
   
   ```

5. Force-push the updated `main` branch to `origin`:

   ```
   git push origin main -f
   
   ```

6. Check out a topic branch from `upstream/rhacs-docs-main`:

   ```
   git checkout -b <topic_branch_name> upstream/rhacs-docs-main
   
   ```

7. Copy the Prow CI script file from `main`:

   ```
   git checkout main -- scripts/prow-smoke-test.sh
   
   ```

8. Commit the changes:

   ```
   git commit -am "<Commit_message>"
   
   ```

9. Push the topic branch to the remote repository:

   ```
   git push origin <topic_branch_name>
   
   ```

10. Open a pull request (PR), review the changes, and merge the PR.

11. Cherry-pick the changes to individual version branches (for example, `rhacs-docs-4.5` and `rhacs-docs-4.4`).

> **Important:** If the cherry-pick bot fails, perform a manual cherry-pick operation.


---

Originally written for Red Hat product documentation. Copyright Red Hat, Inc. Reproduced here as a writing sample.

[&larr; Back to Quick reference guide](./) &nbsp;|&nbsp; [All writing samples](../../)
