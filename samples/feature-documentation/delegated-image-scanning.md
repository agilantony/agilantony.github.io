---
layout: default
title: "Delegated image scanning"
category: "Feature documentation"
user_story: "DRAFT - As an RHACS administrator, I want to know how to scan images held in isolated registries that are reachable only from my secured clusters, so that I can enable delegated image scanning without exposing those registries to Central."
contributed_to: "RHACS documentation"
---

*Feature documentation* &nbsp;|&nbsp; Contributed to: **RHACS documentation**

> **User story.** DRAFT - As an RHACS administrator, I want to know how to scan images held in isolated registries that are reachable only from my secured clusters, so that I can enable delegated image scanning without exposing those registries to Central.

---

# Delegated Image Scanning

You can have isolated container image registries that are only accessible from your secured clusters. The delegated image scanning feature enables you to scan images from any registry in your secured clusters.

## Enhancing Image Scanning with Delegated Scanning

By default, Central Services Scanner performs both indexing (identifying components) and vulnerability matching (enriching components with vulnerability data) for images observed in your secured clusters, except for images from the OpenShift Container Platform integrated registry.

For images from the OpenShift Container Platform integrated registry, `Scanner-slim` installed in the secured cluster performs indexing, and Central Services Scanner performs vulnerability matching.

Delegated image scanning extends this workflow by allowing `Scanner-slim` to index images from any registry and send the results to Central for vulnerability matching. If `Scanner-slim` is not installed in a secured cluster, scan requests are sent directly to Central.

## Configuring Delegated Image Scanning

A delegated registry configuration controls which registries delegate image scans. For images observed by Sensor, you can delegate scans from no registries, all registries, or specific registries. To delegate scans triggered by the `roxctl` CLI, the Jenkins plugin, or the API, you must also specify a destination cluster and source registry.

### Prerequisites

* `Scanner-slim` must be installed in the secured cluster to scan images.

> **Note:** Enabling `Scanner-slim` is supported on OpenShift Container Platform and Kubernetes secured clusters.

### Procedure

1. In the RHACS portal, navigate to **Platform Configuration → Clusters**.

2. In the **Clusters** view header, click **Manage delegated scanning**.

3. On the **Delegated Image Scanning** page, configure the following settings:

   * **Delegate scanning for:** Choose the delegation scope:
     * **None** (default): No images are scanned by secured clusters, except images from the OpenShift Container Platform integrated registry.
     * **All registries:** All images are scanned by secured clusters.
     * **Specified registries:** Only images matching the configured registries list are scanned by secured clusters.

   * **Select default cluster to delegate to:** Optional. Choose the default cluster that handles CLI and API scan requests, or select **None**.

   * **Add registry** (optional): Specify a source registry and destination cluster (or **None** if not using CLI/API delegation). Add additional entries as needed.

4. Click **Save**.

Image integrations synchronize between Central and Sensor, and Sensor captures pull secrets from each namespace to authenticate with the image registries.


---

Originally written for Red Hat product documentation. Copyright Red Hat, Inc. Reproduced here as a writing sample.

[&larr; Back to Feature documentation](./) &nbsp;|&nbsp; [All writing samples](../../)
