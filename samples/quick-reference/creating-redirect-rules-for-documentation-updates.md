---
layout: default
title: "How to create redirect rules for documentation updates"
category: "Quick reference guide"
user_story: "As a Technical writer at Red Hat, I want to know how to create redirect rules for documentation updates in the OpenShift documentation repository."
contributed_to: "CCS team"
---

*Quick reference guide* &nbsp;|&nbsp; Contributed to: **CCS team**

> **User story.** As a Technical writer at Red Hat, I want to know how to create redirect rules for documentation updates in the OpenShift documentation repository.

---

# Creating Redirect Rules for Documentation Updates

You need to create redirect rules when you migrate or reorganize content within the OpenShift documentation repository to ensure readers are directed to the most up-to-date content.

The following example creates a temporary `302` redirect from `/acs/4.5/operating/manage-compliance-operator/compliance-operator-rhacs.html` to `/acs/latest/operating/compliance-operator-rhacs.html` within the Red Hat Advanced Cluster Security for Kubernetes (RHACS) documentation.

> **Note:** RHACS documentation is located in the `rhacs-docs-main` branch of the OpenShift documentation repository.

## Procedure

1. Open your terminal window.
2. Navigate to the OpenShift documentation Git repository.
3. Check out the `main` branch:

   ```bash
   git checkout main
   ```

4. Fetch upstream changes, rebase against `upstream/main`, and force-push to `origin/main`:

   ```bash
   git fetch upstream && git rebase upstream/main && git push origin main -f
   ```

5. Check out a topic branch from `upstream/main`:

   ```bash
   git checkout -b <topic_branch_name> upstream/main
   ```

6. Add the redirect rule:

   a. Open `.s2i/httpd-cfg/01-commercial.conf` in your default text editor.

   b. Locate the RHACS redirects section.

   c. Add the following rule (reference: [openshift-docs#78035](https://github.com/openshift/openshift-docs/pull/78035)):

      ```apache
      #redirect Managing compliance and Compliance Operator pages as per https://github.com/openshift/openshift-docs/pull/78035
      RewriteRule ^acs/(4\.5)/operating/manage-compliance-operator/compliance-operator-rhacs\.html$ /acs/latest/operating/compliance-operator-rhacs.html [NE,R=302]
      ```

   d. Save your changes and exit the editor.

7. Commit your changes and push the topic branch to your remote repository.
8. Open a pull request (PR), review the changes, and merge the PR.

Once merged, requests to `/acs/4.5/operating/manage-compliance-operator/compliance-operator-rhacs.html` redirect with HTTP `302` to `/acs/latest/operating/compliance-operator-rhacs.html`.


---

Originally written for Red Hat product documentation. Copyright Red Hat, Inc. Reproduced here as a writing sample.

[&larr; Back to Quick reference guide](./) &nbsp;|&nbsp; [All writing samples](../../)
