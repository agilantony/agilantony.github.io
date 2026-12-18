---
layout: default
title: "How to use the Tig tool to browse commit logs"
category: "Quick reference guide"
user_story: "As a Technical writer at Red Hat, I want to know how to use the Tig tool to search the commit logs."
contributed_to: "CCS toolbox team"
---

*Quick reference guide* &nbsp;|&nbsp; Contributed to: **CCS toolbox team**

> **User story.** As a Technical writer at Red Hat, I want to know how to use the Tig tool to search the commit logs.

---

# Using Tig to Browse Git Logs

## Tig Overview

Tig is a command-line tool that provides a text-mode interface for browsing Git repositories. With Tig, you can navigate commit logs, inspect file history, check line-level blame information, and review stashes or repository status without leaving the terminal.

## Prerequisites

* Install `tig`:

  ```bash
  $ sudo dnf install tig
  ```

## Browsing the Commits in Your Current Branch

### Procedure

1. Open a terminal window.
2. Navigate to an active Git repository.
3. Launch Tig:

   ```bash
   $ tig
   ```

Tig displays the commit log for the current branch.

### Basic Navigation Keys

* **Up / Down Arrow keys:** Scroll through commits.
* **Enter:** View detailed information about a commit.
* **h:** Open the help menu with navigation and command options.
* **q:** Exit Tig.

## Browsing the Commit History for a Single File

This example shows how to view the commit history for `modules/common-attributes.adoc`.

### Procedure

* Browse the full commit history of the file:

  ```bash
  $ tig modules/common-attributes.adoc
  ```

* Narrow the commit history to a date range (1 January through 31 March 2024):

  ```bash
  $ tig --after="2024-01-01" --before="2024-03-31" -- modules/common-attributes.adoc
  ```

## Browsing Who Changed a File

This example shows how to inspect line-by-line authorship and the commits that introduced changes to `modules/common-attributes.adoc`.

### Procedure

* Run Tig blame on the file:

  ```bash
  $ tig blame modules/common-attributes.adoc
  ```

### Example Output

```text
| f64984d Kerry Carmichael | 2022-10-19 14:30 -0400  1 // The {product-title} a   |
| e04c6c3 Paul Needle      | 2021-03-10 10:14 +0000  2 // {product-title} and {   |
| e04c6c3 Paul Needle      | 2021-03-10 10:14 +0000  3 // See https://github.co   |
| e04c6c3 Paul Needle      | 2021-03-10 10:14 +0000  4 // Other common attribut   |
| 509a415 Vikram Goyal     | 2018-11-20 14:26 +1000  5 :data-uri:                |
| 509a415 Vikram Goyal     | 2018-11-20 14:26 +1000  6 :icons:                   |
| 509a415 Vikram Goyal     | 2018-11-20 14:26 +1000  7 :experimental:            |
| 509a415 Vikram Goyal     | 2018-11-20 14:26 +1000  8 :toc: macro               |
| 509a415 Vikram Goyal     | 2018-11-20 14:26 +1000  9 :toc-title:               |
```

## Browsing Your Stash

Use `tig stash` to review saved stashes and avoid losing track of work in progress.

### Procedure

* View stash entries:

  ```bash
  $ tig stash
  ```

### Example Output

```text
2024-04-17 16:53 +0530 Agil Antony     WIP on ROX23460-rhacs-docs-4.4: af64914
2024-03-06 14:12 +0530 Agil Antony     WIP on rhacs-docs-4.4: 2433d540fc Merge
2023-01-13 20:06 +0530 Somebody Unknown WIP on ROX13642-rhacs-docs: 39706e9142
2023-01-13 19:49 +0530 Somebody Unknown WIP on ROX13642-rhacs-docs: 39706e9142
2023-01-13 14:50 +0530 Somebody Unknown WIP on ROX13642-rhacs-docs: 39706e9142
2022-12-07 15:49 +0530 Somebody Unknown WIP on main: 76cd7fe207 Revert "[OSDOCS...
```

## Browsing the Status of Your Git Repository

Use `tig status` to inspect staged, unstaged, and untracked files.

### Procedure

1. Open a terminal window.
2. Navigate to the active Git repository.
3. Launch Tig status:

   ```bash
   $ tig status
   ```

### Example Output

```text
On branch ROX23460-rhacs-docs-4.4. Your branch is ahead of 'upstream/rhacs-docs...
Changes to be committed:
(no files)
Changes not staged for commit:
(no files)
Untracked files:
(no files)
```

## Performing a Case-Insensitive Search

This example searches for `"rhacs"` (case-insensitive) inside `modules/common-attributes.adoc`.

### Procedure

* Run Tig grep:

  ```bash
  $ tig grep -i rhacs modules/common-attributes.adoc
  ```

### Example Output

```text
modules/common-attributes.adoc
37 :rh-rhacs-first: Red{nbsp}Hat Advanced Cluster Security for Kubernetes (RHACS)
38 :rh-rhacscs-first: Red{nbsp}Hat Advanced Cluster Security Cloud Service (RHACS Cloud Service)
58 :rhacs-version: 4.4.1
65 :product-title-short: RHACS
67 :product-title-managed-short: RHACS Cloud Service
```


---

Originally written for Red Hat product documentation. Copyright Red Hat, Inc. Reproduced here as a writing sample.

[&larr; Back to Quick reference guide](./) &nbsp;|&nbsp; [All writing samples](../../)
