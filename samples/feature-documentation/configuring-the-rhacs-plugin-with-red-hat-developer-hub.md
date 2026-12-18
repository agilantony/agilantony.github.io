---
layout: default
title: "Configuring and integrating the RHACS plugin with Red Hat Developer Hub"
category: "Feature documentation"
user_story: "As an RHACS administrator, I want to integrate the RHACS plugin with Red Hat Developer Hub (RHDH) so that I can view security insights, including vulnerability data and policy violations, directly within the RHDH environment without switching between different platforms."
contributed_to: "RHACS documentation"
---

*Feature documentation* &nbsp;|&nbsp; Contributed to: **RHACS documentation**

> **User story.** As an RHACS administrator, I want to integrate the RHACS plugin with Red Hat Developer Hub (RHDH) so that I can view security insights, including vulnerability data and policy violations, directly within the RHDH environment without switching between different platforms.

---

# Configuring and Integrating the RHACS Plugin with Red Hat Developer Hub

By configuring and integrating the Red Hat Advanced Cluster Security for Kubernetes (RHACS) plugin with Red Hat Developer Hub (RHDH), you can view security information, assess risks, and take proactive security actions for your deployments without leaving the RHDH environment.

> **Technology Preview Notice:** Integration of vulnerability findings into RHDH is a Technology Preview feature only. Technology Preview features are not supported with Red Hat production service level agreements (SLAs) and might not be functionally complete. Red Hat does not recommend using them in production.

## Prerequisites

* You have enabled the RHACS plugin installation in RHDH (see the RHDH documentation for installing dynamic plugins using the Helm chart).

## Procedure

1. Create an `app-config.yaml` file containing the `proxy` and `acs` stanzas:

   ```yaml
   proxy:
     endpoints:
       /acs:
         acs:
           target: ${ACS_API_URL}
           headers:
             authorization: Bearer ${ACS_API_KEY}
           acsUrl: ${ACS_API_URL}
   ```

2. Enable the RHACS plugin:

   * Navigate to the dynamic plugins configuration file in your RHDH setup.

   * Add the plugin configuration, for example:

     ```yaml
     package: https://github.com/RedHatInsights/backstage-plugin-advanced-cluster-security/releases/download/v0.1.1/redhatinsights-backstage-plugin-acs-dynamic-0.1.1.tgz
     integrity: sha256-9JeRK2jN/Jgenf9kHwuvTvwTuVpqrRYsTGL6cpYAzn4=
     disabled: false
     pluginConfig:
       dynamicPlugins:
         frontend:
           redhatinsights.backstage-plugin-acs:
             entityTabs:
               path: /acs
               title: RHACS
               mountPoint: entity.page.acs
             mountPoints:
               - mountPoint: entity.page.acs/cards
                 importName: EntityACSContent
                 config:
                   layout:
                     gridColumnEnd:
                       lg: span 12
                       md: span 12
                       xs: span 12
     ```

3. Add annotations for entities in the RHDH catalog:

   To display vulnerability data, each component entity in the RHDH catalog must reference the RHACS deployments. The following entity kinds are associated with the RHDH catalog:

   * API
   * Component
   * Domain
   * Group
   * Location
   * Resource
   * System
   * Template
   * User

   * Navigate to the entity configuration file for your service in your RHDH setup.

   * Add the `acs/deployment-name` annotation, for example:

     ```yaml
     apiVersion: backstage.io/v1alpha1
     kind: Component
     metadata:
       name: test-service
       annotations:
         acs/deployment-name: test-deployment-1, test-deployment-2, test-deployment-3
     ```

## Verification

1. In the RHDH portal, click **Catalog**.

2. Click an entity and verify that the **RHACS** tab appears.

3. Click the **RHACS** tab to view violations and vulnerability data.


---

Originally written for Red Hat product documentation. Copyright Red Hat, Inc. Reproduced here as a writing sample.

[&larr; Back to Feature documentation](./) &nbsp;|&nbsp; [All writing samples](../../)
