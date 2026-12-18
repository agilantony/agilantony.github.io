---
layout: default
title: "How to create Prow jobs for the openshift-docs branches"
category: "Quick reference guide"
user_story: "As a Technical writer at Red Hat, I want to know how to create Prow jobs for openshift-docs branches in the OpenShift documentation repository."
contributed_to: "CCS team"
---

*Quick reference guide* &nbsp;|&nbsp; Contributed to: **CCS team**

> **User story.** As a Technical writer at Red Hat, I want to know how to create Prow jobs for openshift-docs branches in the OpenShift documentation repository.

---

# Creating Prow jobs for `openshift-docs` branches

Consider a use case where you want to create a Prow job for the `rhacs-docs-4.8` branch.

## Prerequisites

1. Install **Podman**.

2. Fork the [openshift/release](https://github.com/openshift/release) repository.

3. Clone the OpenShift release repository to `$HOME/release`:

   > **Important:** If you have already cloned the repository, keep it up to date before starting:
   >
   > ```bash
   > cd $HOME/release
   > git checkout master
   > git fetch upstream
   > git rebase upstream/master
   > ```

   a. Clone your fork:

      ```bash
      git clone git@github.com:agantony/release.git $HOME/release
      ```

   b. Add the upstream remote:

      ```bash
      git remote add upstream git@github.com:openshift/release.git
      ```

4. Create a new branch:

   a. Switch to `$HOME/release`:

      ```bash
      cd $HOME/release
      ```

   b. Create the branch from `upstream/master`:

      ```bash
      git checkout -b <new_branch_name> upstream/master
      ```

5. **macOS only:** Install and link `gettext`:

   ```bash
   brew install gettext
   brew link --force gettext
   ```

## Procedure

1. Switch to your `openshift-docs` directory.

2. Check out the `main` branch:

   ```bash
   git checkout main
   ```

3. Create the new branch configuration using the helper script:

   ```bash
   ./scripts/prow/add-new-prow-config.sh 4.8 rhacs-docs-4.8 "openshift-acs"
   ```

   Example output:

   ```text
   New Prow job created:
   /home/agantony/release/ci-operator/config/openshift/openshift-docs/openshift-openshift-docs-rhacs-docs-4.8.yaml
   ```

4. Switch to the `$HOME/release` directory.

5. Verify that the new build configuration exists:

   ```bash
   ls /home/agantony/release/ci-operator/config/openshift/openshift-docs/openshift-openshift-docs-rhacs-docs-4.8.yaml
   ```

6. Generate the remaining Prow build configuration using Podman:

   a. Generate `prow-config`:

      ```bash
      make prow-config CONTAINER_ENGINE=podman WHAT=openshift/openshift-docs
      ```

   b. Generate `ci-operator-config`:

      ```bash
      make CONTAINER_ENGINE=podman ci-operator-config WHAT=openshift/openshift-docs
      ```

   c. Generate jobs:

      ```bash
      make jobs CONTAINER_ENGINE=podman WHAT=openshift/openshift-docs
      ```

7. Check the working directory and untracked files:

   ```bash
   git status
   ```

   Example output:

   ```text
   On branch ROX28710-master
   Your branch is up to date with 'upstream/master'.
   Untracked files:
     ci-operator/config/openshift/openshift-docs/openshift-openshift-docs-rhacs-docs-4.8.yaml
     ci-operator/jobs/openshift/openshift-docs/openshift-openshift-docs-rhacs-docs-4.8-presubmits.yaml
   ```

8. Commit your changes and open a PR against the `openshift/release` `master` branch. Ensure Prow CI tests pass, then add a `/pj-rehearse` comment to verify the new build.

   > **Important:** If any of the following checks are missing (`openshift-docs-asciidoctor`, `openshift-docs-lint-topicmaps`, `openshift-docs-jira-links`, `openshift-docs-vale-review`):
   >
   > a. Check out `main` in `openshift-docs`.
   > b. Fetch upstream and rebase.
   > c. Run `./scripts/prow/add-new-prow-config.sh 4.8 rhacs-docs-4.8 "openshift-acs"`.
   > d. Return to `$HOME/release`.
   > e. Rerun `make prow-config`, `make ci-operator-config`, and `make jobs` with `CONTAINER_ENGINE=podman WHAT=openshift/openshift-docs`.
   > f. Force-push the result to your PR.
   > g. Squash your commits.

9. Obtain an `/lgtm` approval from a reviewer in the `openshift-docs` `OWNERS` file.

10. Add a `/pj-rehearse ack` comment when ready for merge. Once merged, the jobs go live on the relevant `openshift-docs` branch PRs.

> **Important:** Rebase frequently on the release branch while the PR is open, and rerun the `make` targets after each rebase.


---

Originally written for Red Hat product documentation. Copyright Red Hat, Inc. Reproduced here as a writing sample.

[&larr; Back to Quick reference guide](./) &nbsp;|&nbsp; [All writing samples](../../)
