---
layout: default
title: "RHACS Cloud Service service description"
category: "Service description"
user_story: "As a prospective customer of RHACS Cloud Service, I want to know the service offerings with RHACS Cloud Service."
contributed_to: "RHACS documentation"
---

*Service description* &nbsp;|&nbsp; Contributed to: **RHACS documentation**

> **User story.** As a prospective customer of RHACS Cloud Service, I want to know the service offerings with RHACS Cloud Service.

---

# RHACS Cloud Service service description

## Introduction to RHACS

Red Hat Advanced Cluster Security for Kubernetes (RHACS) is an enterprise-ready, Kubernetes-native container security solution that helps you build, deploy, and run cloud-native applications more securely.

Red Hat Advanced Cluster Security Cloud Service (RHACS Cloud Service) provides Kubernetes-native security as a service. Red Hat maintains, upgrades, and manages your **Central** services—including the UI, data storage, API, and image scanning capabilities—deployed through the Red Hat Hybrid Cloud Console as an individual control plane.

You manage the **Secured Clusters** (OpenShift or Kubernetes clusters) that connect to Central. Secured Cluster services can include optional vulnerability scanning, admission control, and runtime/compliance data collection.

## Architecture

RHACS Cloud Service is hosted on Amazon Web Services (AWS) across two regions (`eu-west-1` and `us-east-1`), using cloud provider network access points. Each tenant uses highly available egress proxies spread across three availability zones.

## Billing

Subscriptions can be purchased on the AWS Marketplace and are billed hourly per secured core (vCPU of a node belonging to a secured cluster).

> **Example:** Two secured clusters, each with 5 nodes of 8 vCPUs (for example, `m7g.2xlarge`), total $2 \times 5 \times 8 = 80$ secured cores.

## Security and compliance

Data in Central is encrypted in transit and at rest, stored with replication and high availability, and backed up on a regular schedule. Cloud data centers support performance and data residency requirements.

### Information security guidelines, roles, and responsibilities

* Red Hat's information security guidelines align with the NIST Cybersecurity Framework and are not outsourced to third parties (see RH-ISIRT resources for FIRST and TF-CSIRT).

* Red Hat maintains ISO 27001 certification for its ISMS and applies the Red Hat Enterprise Security Standard (ESS).

* RHACS Cloud Service runs on OpenShift Dedicated on AWS (aligned with ISO 27001, ISO 27017, ISO 27018, PCI DSS, SOC 2 Type 2, and HIPAA) and follows NIST SSDF practices via SSML.

* Global SRE operates 24x7 with a 99.95% availability SLA and 24x7 phone/chat support. Controls include:

  * Audited SRE access to data plane clusters through the backplane.

  * Deployment of Red Hat registry images only (matching self-managed releases).

  * Per-tenant mTLS CAs for in-transit encryption, plus SELinux, namespace, and network policy isolation.

  * Dedicated RDS database instances per tenant.

### Vulnerability management program

Build-time scanning, Product Security tracking, and runtime scanning are paired with periodic updates and rapid patching for critical/important advisories (RHSAs) and urgent/selected high-priority bug fixes (RHBAs).

### Security exams and audits

RHACS Cloud Service does not currently hold standalone external certifications or attestations, while the Red Hat Information Risk and Security Team holds ISO 27001:2013 ISMS certification.

### Systems interoperability security

Supports registries, CI systems, notifications, workflow tools (ServiceNow, Jira), SIEMs, APIs, and webhooks. Uses mTLS for authentication and end-to-end encryption without requiring a VPN; IP allowlists and file transfers (including SFTP) are not supported.

### Malicious code prevention

Runs on read-only RHCOS user space with RHACS runtime monitoring and SELinux hardening (anti-virus is not used on Linux hosts). Uses SentinelOne and `osquery` for endpoint security and scans third-party JavaScript libraries in build images.

### Systems development lifecycle security

Aligned with OWASP and ISO 12207:2017, with threat modeling, automated scanning, public container scan visibility (for example, the Red Hat Ecosystem Catalog Security tab), and end-of-life support planning for third-party dependencies.

### Software bill of materials (SBOM)

Red Hat publishes machine-readable SBOMs (beta SPDX files at `https://access.redhat.com/security/data/sbom/beta/spdx/`) to support procurement, audits, and VEX/CSAF-VEX risk assessments.

### Data centers and providers

Third-party providers supporting subscription/support infrastructure include Flexential (Raleigh primary DB), Digital Realty (Phoenix secondary backup DB), Salesforce (ticketing), AWS (capacity), Akamai (WAF/DDoS), and Iron Mountain (sensitive media destruction).

### Access control

User accounts use RBAC. SRE access to Central uses OpenShift RBAC with audited access and immediate revocation upon termination.

### Authentication provider

Configured during Central creation in the Red Hat Hybrid Cloud Console. Red Hat SSO is the default identity provider; local admin login is disabled by default and can only be enabled temporarily by SREs.

### Password management

Follows NIST-aligned complexity requirements (at least 14 characters across at least three character classes, with MFA/2FA on most systems).

### Remote access

Controlled via 2FA VPN, segregated networks with bastion authentication, encrypted sessions, optional customer-initiated Bomgar sessions, and log shipping to Splunk.

### Regulatory compliance

Refer to *Understanding process and security for OpenShift Dedicated* for current compliance details.

### Data protection

#### Data storage media protection

Uses access logging, automated termination, least privilege, and NIST/FIPS-aligned encryption in transit and at rest (including AWS KMS-managed keys for RDS, rotated annually).

#### Data retention and destruction

Records are retained as legally or operationally required and destroyed using secure procedures when no longer needed.

#### Multi-tenancy

Isolates tenants via OpenShift namespaces, SELinux, and dedicated RDS instances.

#### Data ownership

Customer metadata in RDS is owned by the customer; Red Hat accesses it only for troubleshooting with permission and audited privilege escalation. On termination, Red Hat can perform a logical/disk wipe on request (physical media destruction is not offered by cloud providers).

Breach containment actions:

* Disconnect all secured clusters from the cluster management page.

* Disable access on the Access Control page.

* Delete the RHACS instance (which also deletes its RDS instance).

## Metrics and logging

* **Service metrics:** Internal to Red Hat.

* **Customer metrics:** Core capacity usage is available via Subscription Watch or the Subscriptions page.

* **Service logging:** Component logs are internal to Red Hat and not directly exposed to customers.

## Updates and upgrades

Red Hat schedules and executes Central updates/upgrades with commercially reasonable advance notice; upgrades are transparent and require no update-site connectivity. Customers must keep Secured Cluster services upgraded for compatibility (automatic upgrades are recommended).

## Availability

Multi-AZ deployment protects against single-zone or provider failures.

## Backup and disaster recovery

Encrypted snapshots are stored in regional object storage (AWS S3) as a precautionary SRE measure; Red Hat does not commit to a specific RPO or RTO. Customers should deploy multi-AZ Secured Clusters, and DR plans are reviewed/tested at least annually in Tier 3 facilities.

## Getting support for RHACS Cloud Service

Use the Red Hat Customer Portal for knowledgebase search, support cases, and documentation, and use Insights in RHACS Cloud Service to identify cluster issues.

## Service removal

Delete the RHACS Cloud Service Central instance from the Red Hat Hybrid Cloud Console. Removal is permanent and automatically deletes associated components.

## Pricing

See *Product Appendix 4: Red Hat Online Services* for subscription fees.

## Service level agreement

See *Product Appendix 4: Red Hat Online Services* for SLA terms.


---

Originally written for Red Hat product documentation. Copyright Red Hat, Inc. Reproduced here as a writing sample.

[&larr; Back to Service description](./) &nbsp;|&nbsp; [All writing samples](../../)
