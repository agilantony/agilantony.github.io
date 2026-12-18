---
layout: default
title: "Telemetry guide"
category: "Feature documentation"
user_story: "As an RHACS administrator, I want to know about the telemetry feature and the steps for opting out of telemetry data collection."
contributed_to: "RHACS documentation"
---

*Feature documentation* &nbsp;|&nbsp; Contributed to: **RHACS documentation**

> **User story.** As an RHACS administrator, I want to know about the telemetry feature and the steps for opting out of telemetry data collection.

---

# Red Hat Advanced Cluster Security for Kubernetes 4.5 Telemetry

Guidance on understanding telemetry and the steps for opting out of telemetry data collection.

## Chapter 1. About Telemetry

Red Hat Advanced Cluster Security for Kubernetes (RHACS) collects anonymized, aggregated information about product usage and product configuration. It helps Red Hat understand how users interact with the product, prioritize improvements, and enhance the user experience.

### 1.1. Information Collected by Telemetry

Telemetry does not collect identifying information such as usernames, passwords, or the names or addresses of user resources.

> **Note:** Telemetry data collection is enabled by default, except for installations with offline mode enabled.

Telemetry collects the following information:

* API, `roxctl` CLI, and user interface (UI) features and settings used in RHACS.

* Time spent on UI screens to help improve the user experience.

* Integrations in use (for example, to identify unused integrations).

* The number of connected secured clusters and their configurations.

* Errors encountered to identify common issues.

## Chapter 2. Opting Out of Telemetry

Whether to opt out of telemetry depends on your specific requirements as well as any applicable regulations or compliance policies.

### 2.1. Consequences of Disabling Telemetry

You can opt out of telemetry in RHACS. However, because telemetry is embedded as a core component, opting out is strongly discouraged—it limits Red Hat's visibility into product usage and areas to prioritize for improvement.

### 2.2. Disabling Telemetry

If you have configured telemetry by setting the key in your environment, you can disable telemetry data collection from the RHACS UI.

#### Procedure

1. In the RHACS portal, go to **Platform Configuration > System Configuration**.

2. In the **System Configuration** header, click **Edit**.

3. Scroll down and set **Online Telemetry Data Collection** to **Disabled**.

## Legal Notice

Copyright © 2024 Red Hat, Inc. Licensed under Creative Commons Attribution-Share Alike 3.0 Unported (`CC-BY-SA`). See the original Red Hat documentation for full trademark and licensing terms.


---

Originally written for Red Hat product documentation. Copyright Red Hat, Inc. Reproduced here as a writing sample.

[&larr; Back to Feature documentation](./) &nbsp;|&nbsp; [All writing samples](../../)
