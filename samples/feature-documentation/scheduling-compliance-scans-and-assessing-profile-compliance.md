---
layout: default
title: "Scheduling compliance scans and assessing profile compliance"
category: "Feature documentation"
user_story: "As an RHACS administrator, I want to know how to schedule compliance scans and assess profile compliance by using the roxctl CLI."
contributed_to: "RHACS documentation"
---

*Feature documentation* &nbsp;|&nbsp; Contributed to: **RHACS documentation**

> **User story.** As an RHACS administrator, I want to know how to schedule compliance scans and assess profile compliance by using the roxctl CLI.

---

# Scheduling Compliance Scans and Assessing Profile Compliance (Technology Preview)

> **Technology Preview:** Scheduling compliance scans and assessing profile compliance is a Technology Preview feature only. Technology Preview features are not supported with Red Hat production service level agreements (SLAs) and might not be functionally complete. Red Hat does not recommend using them in production.

You can create and manage compliance scan schedules on the **Schedules** page to fit your operational needs. Only one schedule can scan the same profile on the same cluster. By viewing and filtering scan results on the **Coverage** page, you can monitor compliance status across all clusters.

## Customizing and Automating Your Compliance Scans

Create a compliance scan schedule to automate recurring checks.

> **Note:** You cannot create multiple scan schedules for the same profile on a single cluster.

### Prerequisites

* You have installed the Compliance Operator.

* The Compliance Operator is running.

* Currently, the compliance feature and the Compliance Operator evaluate only infrastructure and platform compliance, and do not support Amazon Elastic Kubernetes Service (EKS).

### Procedure

1. In the RHACS portal, click **Compliance -> Schedules**.

2. Click **Create scan schedule**.

3. On the **Create scan schedule** page, enter:

   * **Name:** A name to identify the scan.

   * **Description:** The reason for the scan.

   * **Schedule:**

     * **Frequency:** `Daily`, `Weekly`, or `Monthly`.

     * **On day(s):** Select one or more days (`Monday`–`Sunday`, `The first of the month`, or `The middle of the month`). Applies only to `Weekly` or `Monthly` schedules.

     * **Time:** Type and select the time in `hh:mm`.

4. Click **Next**.

5. On the **Clusters** page, select one or more clusters to include, then click **Next**.

6. On the **Profiles** page, select one or more profiles to include, then click **Next**.

7. *(Optional)* Configure email delivery destinations for manually triggered reports:

   a. Expand **Add delivery destination**.

   b. Select an **Email notifier** from the drop-down list.

   c. *(Optional)* Create a new email notifier integration:

      1. From **Select a notifier**, click **Create email notifier**.

      2. Provide **Integration name**, **Email server**, **Username**, **Password**, and optional **From**, **Sender**, **Default recipient**, and **Annotation key for recipient**.

      3. *(Optional)* Configure security checkboxes/options: **Enable unauthenticated SMTP** (not recommended), **Disable TLS certificate validation (insecure)** (not recommended), and **Use STARTTLS (requires TLS to be disabled)** (`Disabled`, `Plain`, or `Login`).

      4. Click **Save integration**.

   d. Enter one or more comma-separated addresses in **Distribution list**.

   e. *(Optional)* Customize the email template:

      1. Click the pencil icon.

      2. Enter **Email subject** and click **Next**.

      3. Compose **Email body** and click **Apply**.

8. Review your scan configuration and click **Save**.

### Verification

1. Go to **Compliance -> Schedules** and select the scan schedule you created.

2. In the **Clusters** section, confirm the operator status is healthy.

3. *(Optional)* Edit the schedule via **Actions -> Edit scan schedule** and click **Save**.

4. *(Optional)* Manually send a report via **Actions -> Send report** (requires a configured email delivery destination).

## Assessing Profile Compliance Across Clusters

Use the **Coverage** page to assess node and platform compliance across clusters.

### Prerequisites

* Compliance Operator installed and running (EKS is not supported; infrastructure and platform compliance only).

* At least one compliance scan schedule created.

### Procedure

* In the RHACS portal, click **Compliance -> Coverage**.

## Coverage Page Overview

Schedule filters applied on the **Coverage** page remain active across coverage views until cleared. You can inspect results for a single profile and group profiles by benchmark using the toggle group; compliance percentage reflects passed checks relative to total checks.

* **Checks view:** Lists profile checks with **Check**, **Controls**, **Fail status**, **Pass status**, **Manual status**, **Other status**, and **Compliance**.

* **Clusters view:** Lists clusters with **Cluster**, **Last scanned**, **Fail status**, **Pass status**, **Manual status**, **Other status**, and **Compliance**.

## Monitoring and Analyzing the Health of Your Clusters

### Procedure

1. Wait for the Compliance Operator to return scan results (this can take a few minutes).

2. Click **Compliance -> Coverage**.

3. Select a cluster to view individual scan details.

4. *(Optional)* Filter by profile check name in **Filter by keyword**.

5. *(Optional)* Filter by one or more statuses from the **Compliance status** drop-down (`Pass`, `Fail`, `Error`, `Info`, `Manual`, `Not Applicable`, `Inconsistent`).

## Compliance Scan Status Overview

| Status | Description | 
| ----- | ----- | 
| Fail | The compliance check failed. | 
| Pass | The compliance check passed. | 
| Not Applicable | Skipped the compliance check because it was not applicable. | 
| Info | The compliance check gathered data, but RHACS could not make a pass or fail determination. | 
| Error | The compliance check failed due to a technical issue. | 
| Manual | Manual intervention is required to ensure compliance. | 
| Inconsistent | The compliance scan data is inconsistent and requires closer inspection and targeted resolution. | 

## Additional Resources

* *Using the Compliance Operator with Red Hat Advanced Cluster Security for Kubernetes*

* *Customizing and automating your compliance scans*


---

Originally written for Red Hat product documentation. Copyright Red Hat, Inc. Reproduced here as a writing sample.

[&larr; Back to Feature documentation](./) &nbsp;|&nbsp; [All writing samples](../../)
