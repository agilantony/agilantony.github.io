---
layout: default
title: "Troubleshooting Central"
category: "Troubleshooting guide"
user_story: "As an RHACS administrator, I want to know how to backup and restore the Central database by using the roxctl CLI."
contributed_to: "RHACS documentation"
---

*Troubleshooting guide* &nbsp;|&nbsp; Contributed to: **RHACS documentation**

> **User story.** As an RHACS administrator, I want to know how to backup and restore the Central database by using the roxctl CLI.

---

# Red Hat Advanced Cluster Security for Kubernetes 4.5 troubleshooting Central

Use this guide to back up and restore the RHACS Central database using the `roxctl` CLI.

## Chapter 1. Backing up Central database by using the `roxctl` CLI

Central stores information about:

* Activity observed in your clusters.

* Information retrieved from integrated image registries or scanners.

* Red Hat Advanced Cluster Security for Kubernetes (RHACS) configuration.

Regular backups protect configurations, resources, events, and certificates against database failures, corruption, and accidental data loss. You can back up and restore Central using the `roxctl` CLI with either an API token or an administrator password.

### 1.1. On-demand backups by using an API token

Back up the entire RHACS database using an API token.

#### Prerequisites

* An API token with the Admin role.

* The `roxctl` CLI installed.

#### Procedure

1. Set `ROX_API_TOKEN` and `ROX_ENDPOINT`:

   ```
   export ROX_API_TOKEN=<api_token>
   export ROX_ENDPOINT=<address>:<port_number>
   
   ```

2. Initiate a backup for Central:

   ```
   roxctl central backup
   
   ```

   Use `--output` to specify the backup file path; otherwise, `roxctl` writes the backup file to the current working directory.

### 1.2. On-demand backups by using the administrator password

Back up the entire RHACS database using your administrator password.

#### Prerequisites

* The administrator password.

* The `roxctl` CLI installed.

#### Procedure

1. Set `ROX_ENDPOINT`:

   ```
   export ROX_ENDPOINT=<address>:<port_number>
   
   ```

2. Initiate a backup for Central:

   ```
   roxctl -p <admin_password> central backup
   
   ```

   Use `--output` to specify the backup file path; otherwise, `roxctl` writes the backup file to the current working directory.

## Chapter 2. Restoring Central database by using the `roxctl` CLI

Restore the RHACS Central database using `roxctl` with either an API token or an administrator password.

### 2.1. Restoring by using an API token

#### Prerequisites

* A RHACS backup file.

* An API token with the administrator role.

* The `roxctl` CLI installed.

#### Procedure

1. Set `ROX_API_TOKEN` and `ROX_ENDPOINT`:

   ```
   export ROX_API_TOKEN=<api_token>
   export ROX_ENDPOINT=<address>:<port_number>
   
   ```

2. Restore the Central database:

   ```
   roxctl central db restore <backup_file>
   
   ```

### 2.2. Restoring by using the administrator password

#### Prerequisites

* A RHACS backup file.

* The administrator password.

* The `roxctl` CLI installed.

#### Procedure

1. Set `ROX_ENDPOINT`:

   ```
   export ROX_ENDPOINT=<address>:<port_number>
   
   ```

2. Restore the Central database:

   ```
   roxctl -p <admin_password> \
     central db restore <backup_file>
   
   ```

### 2.3. Resuming the restore operation

If a connection drops or you need to go offline during a restore, you can monitor, cancel, or resume it:

* **Check status:** `roxctl central db restore status`

* **Automatic retries:** `roxctl` automatically retries reconnecting for the duration set by `--timeout` (default: 10 minutes).

* **Cancel:** `roxctl central db restore cancel`

* **Resume:** Re-run the original restore command.

> **Important:**
>
> * RHACS caches an in-progress restore for 24 hours during interruptions.
>
> * `--timeout` only affects client-side retries, not the 24-hour server-side cache.
>
> * Restores cannot be resumed across Central pod restarts.
>
> * Restart the restore within 24 hours and before restarting Central, or RHACS cancels it.

## Legal notice

Copyright © 2024 Red Hat, Inc. Licensed under Creative Commons Attribution-Share Alike 3.0 Unported (`CC-BY-SA`). See the original Red Hat documentation for full trademark and licensing terms.


---

Originally written for Red Hat product documentation. Copyright Red Hat, Inc. Reproduced here as a writing sample.

[&larr; Back to Troubleshooting guide](./) &nbsp;|&nbsp; [All writing samples](../../)
