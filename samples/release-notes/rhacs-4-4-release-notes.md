---
layout: default
title: "RHACS 4.4 release notes"
category: "Release notes"
user_story: "As a customer of RHACS, I want to know what is new and what has changed with Red Hat Advanced Cluster Security for Kubernetes in 4.4."
contributed_to: "RHACS documentation"
---

*Release notes* &nbsp;|&nbsp; Contributed to: **RHACS documentation**

> **User story.** As a customer of RHACS, I want to know what is new and what has changed with Red Hat Advanced Cluster Security for Kubernetes in 4.4.

---

# Red Hat Advanced Cluster Security for Kubernetes 4.4 Release Notes

Red Hat Advanced Cluster Security for Kubernetes (RHACS) is an enterprise-ready, Kubernetes-native container security solution that protects applications across the build, deploy, and runtime stages of the application lifecycle. RHACS deploys into your infrastructure and integrates with DevOps tools and workflows to help DevOps and InfoSec teams operationalize security and compliance.

## Release Dates

| RHACS version | Released on |
| :--- | :--- |
| 4.4.0 | 28 March 2024 |
| 4.4.1 | 22 April 2024 |
| 4.4.2 | 20 May 2024 |
| 4.4.3 | 11 June 2024 |
| 4.4.4 | 08 July 2024 |
| 4.4.5 | 29 August 2024 |

## About This Release

RHACS 4.4 includes the following new features, improvements, and updates:

* **Compliance:** New Compliance capabilities (Technology Preview).
* **Network:** Network graph enhancements for internal entities; build-time network policy tools are now generally available.
* **Platform:** Init-bundle GUI improvements; eBPF CO-RE collection enabled by default; bring-your-own database for RHACS Central is now generally available; support for RHACS on ROSA hosted control plane; lifecycle updates; integration with Red Hat OpenShift Cluster Manager and Paladin Cloud to discover unsecured clusters; migration to stock Red Hat OpenShift SCCs during manual upgrade with `roxctl`; cluster discovery using cloud source integrations; short-lived API tokens for Central.
* **Policy:** Enhanced `roxctl deployment check` command; authentication of AWS and GCP integrations using short-lived tokens (Technology Preview).
* **Vulnerability Management:** Scanner V4 using upstream ClairCore (Technology Preview); filter workload CVEs by component and component source.

## New Features

### Scanner V4 Using Upstream ClairCore (Technology Preview)

> **Technology Preview:** Scanner V4 is a Technology Preview feature only. Technology Preview features are not supported with Red Hat production SLAs, might not be functionally complete, and are not recommended for production use.

In RHACS 4.4, Scanner V4 integrates capabilities from StackRox Scanner and upstream Clair V4:

* Consistent and accurate scanning across RHACS and Red Hat Quay.
* Expanded language and OS scanning support (including expanded Golang support and Oracle Linux, SUSE Linux Enterprise, and Photon OS).
* Adoption of `OSV.dev` as the vulnerability database source for supported programming language packages.

> **Note:** Both StackRox Scanner and Scanner V4 are available for scanning workloads in RHACS 4.4. Upgrades and new installations use StackRox Scanner by default; Scanner V4 can be enabled alongside it for image scanning while StackRox Scanner remains required for node and platform scanning. Scanner V4 adds memory and storage requirements.

### New Compliance Capabilities (Technology Preview)

> **Technology Preview:** Compliance 2.0 is a Technology Preview feature only. Requires the Compliance Operator.

RHACS 4.4 integrates with the Compliance Operator so you can configure, schedule, and run infrastructure scans and review results from RHACS. Future planned capabilities include remediating deficiencies and exporting scan results from the dashboard, creating custom profiles, and workload compliance support.

### Build-Time Network Policy Tools (GA)

Available through the `roxctl` CLI:

* `roxctl netpol generate`: Generates Kubernetes network policies by analyzing YAML manifests in a local directory.
* `roxctl netpol connectivity map`: Lists connections allowed by network policies in a project.
* `roxctl netpol connectivity diff`: Lists differences in allowed connections between two project versions.

### Network Graph Enhancements for Internal Entities

Selected connections to private IP addresses inside the cluster—previously misidentified as external entities—now display as internal entities in the Network graph (for example, after service type changes, pod IP changes on restart, or communication with link-local IP addresses).

### Init-Bundle Graphical User Interface Improvements

Provides a streamlined flow for adding and managing secured clusters in the RHACS portal, along with updated guidance for creating init bundles.

### Integration with Red Hat OpenShift Cluster Manager and Paladin Cloud

Discover unsecured clusters across OpenShift and cloud environments (such as Amazon EKS, Google GKE, and Microsoft AKS) by integrating with Red Hat OpenShift Cluster Manager and Paladin Cloud.

### eBPF CO-RE Collection Method Enabled by Default

RHACS 4.4 defaults to runtime collection based on eBPF CO-RE (Compile Once-Run Everywhere), migrating automatically on upgrade unless explicitly overridden. Benefits include broader Linux OS compatibility and smoother offline updates without updating Collector support packages.

### CORE BPF Collection Method GA for `ppc64le`

BPF CO-RE is generally available on `ppc64le` in addition to `x86_64` and `s390x`. Enable it by setting `collector.collectionMethod` to `CORE_BPF`.

### Bring Your Own Database for RHACS Central (GA)

You can use your own PostgreSQL-compatible database with Central (in-cluster or external), deployed close to Central services for optimal performance.

### Support for RHACS on ROSA Hosted Control Plane

RHACS 4.4 supports installing and running both Central and secured cluster services on ROSA hosted control plane (HCP) clusters.

> **Note:** Access to primary nodes containing Kubernetes API server audit logs is restricted on HCP clusters, so runtime policies relying on Kubernetes audit log events are not supported there.

### Enhanced `roxctl deployment check` Command

Adds `--cluster`, `--namespace`, and `--verbose` (including RBAC permission levels and applied network policies), as well as `--file` support for evaluating one or more deployment YAML files.

### Filter Workload CVEs by Component and Component Source

In Vulnerability Management 2.0, filter workload vulnerabilities by component name (for example, `actionpack`) and component source (such as `NODEJS` or `OS`).

### Lifecycle Updates

Extends the RHACS release lifecycle with full and maintenance support phases.

### Authentication of AWS and GCP Integrations Using Short-Lived Tokens (Technology Preview)

> **Technology Preview:** Authentication of AWS and GCP integrations using short-lived tokens is a Technology Preview feature only.

* **AWS (ECR, Security Hub, S3):** Supports STS `AssumeRole` via container IAM roles for Amazon EKS and OpenShift clusters.
* **GCP (Artifact Registry, Container Registry, Security Command Center, Cloud Storage):** Supports workload identity federation for GKE and OpenShift clusters.

### Cluster Discovery Using Cloud Source Integrations

Adds cloud source integrations for Paladin Cloud and Red Hat OpenShift Cluster Manager to match discovered clusters against secured clusters under **Platform Configuration -> Clusters -> Discovered**.

### Short-Lived API Tokens for Central

Supports exchanging OIDC identity tokens for short-lived RHACS-issued API tokens via **Platform Configuration -> Integrations -> Machine access configuration**.

### Migration to Stock Red Hat OpenShift SCCs

Moves away from custom `stackrox-*` SCCs in favor of stock Red Hat OpenShift SCCs during manual upgrades using `roxctl`.

## Notable Technical Changes

* Default `scanner-db` memory increased from `200MiB` to `512MiB`.
* `scanner-slim` reads additional CAs from the `additional-ca-sensor` secret.
* Alpine Linux versions are reported without a leading `v` (for example, `alpine:3.14`).
* Administrator access is no longer required to delegate ad hoc scan requests to secured clusters.
* Autogenerated integrations are deleted on Central startup when `ROX_DISABLE_AUTOGENERATED_REGISTRIES=true`.
* `/v1/administration/usage` is now stable.
* Requests `central-monitoring-tls` and `sensor-monitoring-tls` secrets at startup when OpenShift Monitoring is enabled.
* Introduces `ROX_MEMLIMIT` (integer bytes; soft limit at 95%) to replace `GOMEMLIMIT` in configuration files.
* Publishes open-source Helm charts instead of `stackrox.io` charts.
* Sensor captures runtime events while disconnected from Central.
* Unauthenticated email notifier endpoints can be edited without credentials.
* Collection deletion error messages include both the deleted collection and referencing objects.
* `ROX_SCAN_TIMEOUT` defaults to 10 minutes (up from 6 minutes).
* Authenticated access is required for `/v1/resources`.
* `systemctl Execution` policy does not trigger on version-check arguments.
* `No resource requests or limits specified` is renamed to `No CPU request or memory limit specified`.
* Supports configuring auth provider claim mappings and required attributes in the UI.
* Configurable API token expiration (defaults to 1 year).
* **Network -> Listening Endpoints** adds pod UID and namespace details and removes endpoints for deleted pods.

## Documentation Additions

* Added a comprehensive `roxctl` CLI command reference guide.

## Deprecated and Removed Features

Status legend: **GA** (General Availability), **TP** (Technology Preview), **DEP** (Deprecated), **REM** (Removed), **NA** (Not applicable).

### Tracker

| Feature | RHACS 4.2 | RHACS 4.3 | RHACS 4.4 |
| :--- | :--- | :--- | :--- |
| `definitions.stackrox.io` | GA | GA | DEP |
| `roxctl connectivity-map` | DEP | DEP | DEP |
| `roxctl generate netpol` | DEP | DEP | DEP |
| `/v1/clustercves/suppress` APIs | GA | DEP | DEP |
| `/v1/clustercves/unsuppress` APIs | GA | DEP | DEP |
| `/v1/cve/requests` APIs | GA | DEP | DEP |
| `/v1/nodecves/suppress` APIs | GA | DEP | DEP |
| `/v1/nodecves/unsuppress` APIs | GA | DEP | DEP |
| Vulnerability Management (1.0) menu item | GA | DEP | DEP |
| Vulnerability Report Creator permission | DEP | DEP | DEP |
| `/v1/availableAuthProviders` endpoint | GA | GA | DEP |
| `/v1/tls-challenge` endpoint | GA | GA | DEP |
| Reporting of Istio vulnerabilities | GA | GA | DEP |
| Custom SCCs (`stackrox-collector`, `stackrox-admission-control`, `stackrox-sensor`) | DEP | DEP | REM |
| CIS Docker v1.2.0 compliance standard | DEP | DEP | REM |
| PCI DSS 3.2.1 compliance standard | DEP | DEP | REM |
| NIST SP 800-53 compliance standard | DEP | DEP | REM |
| NIST SP 800-190 compliance standard | DEP | DEP | REM |
| HIPAA 164 compliance standard | DEP | DEP | REM |
| CIS Kubernetes v1.5 compliance standard | DEP | DEP | REM |
| Image pull secret name references (Central & secured cluster components) | GA | DEP | REM |

### Deprecated Features

* `/v1/availableAuthProviders` is deprecated; plan for authenticated access with at least `READ` permission on `Access`.
* `/v1/tls-challenge` is deprecated; plan for proper authentication on all interactions.
* Reporting of Istio vulnerabilities is deprecated.

### Removed Features

* Support for older Helm versions removed; requires Helm 3.9.0 or later.
* Compliance sunburst widgets removed.
* Docker CIS benchmark removed.
* Custom `stackrox-*` SCCs replaced by default SCCs.
* Automatic service account references for legacy named image pull secrets removed; list required secrets explicitly via Helm (`imagePullSecrets.useExisting`) or Operator (`spec.imagePullSecrets`).

## Notice of Upcoming Changes

* Deployment and secret search terms (`Environment Key`, `Environment Value`, `Environment Variable Source`, `Volume Destination`, `Volume Name`, `Volume ReadOnly`, `Volume Source`, `Volume Type`, `Secret`, `Secret Path`, `Secret Type`, `Cert Expiration`, `Image Pull Secret Registry`) are slated for deprecation/removal and can be toggled via environment flags (`ROX_DEPLOYMENT_ENVVAR_SEARCH`, `ROX_DEPLOYMENT_VOLUME_SEARCH`, `ROX_DEPLOYMENT_SECRET_SEARCH`, `ROX_SECRET_FILE_SEARCH`).
* **Integrations -> Init Bundle** page is planned for removal in a future release.
* `definitions.stackrox.io` is deprecated and planned for removal.
* Upgrades from RHACS 3.74.x or earlier must stop at 4.4.x before upgrading to 4.5 or later.
* StackRox Scanner enters maintenance mode with ongoing feature development focused on Scanner V4.

## Bug Fixes

### Resolved in Version 4.4.0 (28 March 2024)

* Reduced allocations in Sensor process indicator evaluation and increased default max gRPC payload size from 12 MB to 24 MB.
* Fixed Jira Cloud integration priority mappings and added creation checks plus a checkbox to disable priority settings.
* Added `deployments/scale` to validating webhook resources/actions so scaling from 0 enforces policies.
* Fixed a network-related flake in user profile test execution.
* Made compliance trigger scan calls asynchronous with API support for retrieving latest runs.
* Fixed editing custom vulnerability reports losing report scope references when more than 10 collections exist.

### Resolved in Version 4.4.1 (22 April 2024)

* Fixed filtering newly added or updated policies by category with `roxctl`.

### Resolved in Version 4.4.2 (20 May 2024)

* **Bug fixes:** Fixed Collector `CrashLoopBackOff` on nodes with 128+ cores using `CORE_BPF`; updated Scanner baseline vulnerability data for Red Hat security feed compatibility; fixed network graph crashes/rendering errors on mixed 4.3.6/earlier Central and 4.4.0+ Sensor versions; added `ROX_API_TOKEN_FILE` for `roxctl`; fixed alert updates when violations change.
* **Changes:** Default telemetry endpoint set to a Red Hat proxy.
* **Security updates:** Go updated to 1.20.12; `golang.org/x/net` updated from `v0.22.0` to `v0.23.0`.

### Resolved in Version 4.4.3 (11 June 2024)

* **Bug fixes:** Fixed Scanner V4 scanning registries with untrusted TLS certificates when TLS verification is skipped.
* **Updates:** Collector updated for RHEL 9.4 and kernels newer than `v6.7-rc5`; added DB statistics to diagnostic bundles; updated `github.com/containers/image/v5` (`v5.29.3`) and `github.com/docker/docker` (`v24.0.9`).

### Resolved in Version 4.4.4 (08 July 2024)

* **Bug fixes:** Fixed Sensor image scan cache bypass after upgrading from 4.4.0 to 4.4.1 with unqualified search registries; restored the Namespace filter on the Violations page.
* **Updates:** Reduced Scanner V4 policy noise (fixable criteria, severity adjustments, and HTTP/2 DoS policy disabled by default); ensured Sensor completes TLS handshakes during secret synchronization.

### Resolved in Version 4.4.5 (29 August 2024)

* **Bug fixes:** Fixed Sensor pull-secret lookup for `openshift.io/internal-registry-auth-token.service-account`; fixed policy enforcement status discrepancies between Configuration Management and Violations; resolved vulnerability reporting differences between Vulnerability Management 2.0 and 1.0.
* **Security vulnerabilities:** Addressed `CVE-2024-3727`, `CVE-2024-37298`, and `CVE-2024-6104`.

## Known Issues

* On OpenShift Container Platform 4.12 on IBM Power (`ppc64le`), `CORE_BPF` does not work properly; from RHACS 4.4.1+, Collector automatically falls back to `EBPF` (offline clusters require a support package).

## Image Versions

| Image | Description | Current version (4.4.5) |
| :--- | :--- | :--- |
| Main | Central, Sensor, Admission controller, Compliance, and `roxctl` | `registry.redhat.io/advanced-cluster-security/rhacs-main-rhel8:4.4.5` |
| Central DB | PostgreSQL database storage for Central | `registry.redhat.io/advanced-cluster-security/rhacs-central-db-rhel8:4.4.5` |
| Scanner / Scanner Slim / Scanner DB | Image and node scanning and vulnerability definitions | `rhacs-scanner-rhel8:4.4.5`, `rhacs-scanner-slim-rhel8:4.4.5`, `rhacs-scanner-db-rhel8:4.4.5` (under `registry.redhat.io/advanced-cluster-security/`) |
| Scanner V4 | Image scanning | `registry.redhat.io/advanced-cluster-security/rhacs-scanner-v4-rhel8:4.4.5` |
| Scanner V4 DB | Vulnerability definitions and scan results for Scanner V4 | `registry.redhat.io/advanced-cluster-security/rhacs-scanner-v4-db-rhel8:4.4.5` |
| Collector | Runtime activity collection | `registry.redhat.io/advanced-cluster-security/rhacs-collector-rhel8:4.4.5`, `rhacs-collector-slim-rhel8:4.4.5` |


---

Originally written for Red Hat product documentation. Copyright Red Hat, Inc. Reproduced here as a writing sample.

[&larr; Back to Release notes](./) &nbsp;|&nbsp; [All writing samples](../../)
