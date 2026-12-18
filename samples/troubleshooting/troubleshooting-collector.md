---
layout: default
title: "Troubleshooting Collector"
category: "Troubleshooting guide"
user_story: "As an RHACS administrator, I want to know how to retrieve logs and debug issues with a failing Collector."
contributed_to: "RHACS documentation"
---

*Troubleshooting guide* &nbsp;|&nbsp; Contributed to: **RHACS documentation**

> **User story.** As an RHACS administrator, I want to know how to retrieve logs and debug issues with a failing Collector.

---

# Red Hat Advanced Cluster Security for Kubernetes 4.5 Troubleshooting Collector

Use this guide to retrieve logs and debug issues with a failing RHACS Collector.

## Chapter 1. Retrieving and Analyzing the Collector Logs and Pod Status

The first step in troubleshooting is to retrieve the Collector logs and pod status. Logs help identify root causes, while the most recent pod state reveals termination and failure messages.

### 1.1. Retrieving the Collector Logs

Depending on your environment and access rights, you can retrieve logs in two ways:

* Using `oc` or `kubectl`

* From a RHACS diagnostic bundle

#### 1.1.1. Retrieving the Logs with the `oc` or `kubectl` Command

You can fetch logs from a running Collector pod, or from the previous instance if the pod is restarting.

##### Prerequisites

* Verify permission to list pods and read logs (`kubectl` can be used in place of `oc`):

  ```
  oc auth can-i get pods && oc auth can-i get pods --subresource=logs
  
  ```

##### Procedure

1. List pods labeled `app=collector`:

   ```
   oc get pods -n stackrox -l app=collector
   
   ```

   Example output:

   ```
   collector-vclg5   1/2   CrashLoopBackOff   2 (25s ago)   2m41s
   
   ```

2. Fetch the Collector container logs:

   ```
   oc logs -n stackrox <collector_pod_name> collector
   
   ```

3. (Optional) If the pod is restarting, inspect logs from the previous container instance:

   ```
   oc logs -n stackrox <collector_pod_name> collector --previous
   
   ```

#### 1.1.2. Retrieving Logs from a RHACS Diagnostic Bundle

Download a diagnostic bundle from the RHACS UI and inspect the collected logs for all Collector pods.

### 1.2. Analyzing the Collector Pod Status

Inspect the most recent pod state using `oc describe pod` or `kubectl describe pod`.

#### Procedure

* Describe the Collector pod:

  ```
  oc describe pod -n stackrox <collector_pod_name>
  
  ```

  Example output:

  ```
  # ...
    Last State:     Terminated
      Reason:       Error
      Message:      No suitable kernel object downloaded
      Exit Code:    1
      Started:      Fri, 21 Oct 2022 11:50:56 +0100
      Finished:     Fri, 21 Oct 2022 11:51:25 +0100
  # ...
  
  ```

## Chapter 2. Commonly Occurring Error Conditions

Most errors occur during Collector startup while configuring itself and locating or downloading a kernel driver.

```
Collector startup process
  Parse configuration --(Failure)--> FATAL
         | (Success)
    Analyze host ---------(Failure)--> FATAL
         | (Success)
   Connect to Sensor -----(Failure)--> FATAL
         | (Success)
Search for kernel driver -(Failure)--> FATAL
         | (Success)
  Load kernel driver -----(Failure)--> FATAL
         | (Success)
   Begin collecting
```

If startup fails, the logs include a diagnostic summary:

```
[INFO 2022/11/28 13:21:55] == Collector Startup Diagnostics: ==
[INFO 2022/11/28 13:21:55] Connected to Sensor?                true
[INFO 2022/11/28 13:21:55] Kernel driver available?           true
[INFO 2022/11/28 13:21:55] Driver loaded into kernel?         true
[INFO 2022/11/28 13:21:55] =====================================
```

### 2.1. Unable to Connect to the Sensor

Sensor provides kernel drivers and CIDR blocks needed during startup. Example failure logs:

```
Collector Version: 3.15.0
OS: Ubuntu 20.04.4 LTS
Kernel Version: 5.4.0-126-generic
Starting StackRox Collector...
[INFO 2023/05/13 12:20:43] Hostname: 'hostname'
[...]
[INFO 2023/05/13 12:20:43] Sensor configured at address: sensor.stackrox.svc:9998
[INFO 2023/05/13 12:20:43] Attempting to connect to Sensor
[INFO 2023/05/13 12:21:13] == Collector Startup Diagnostics: ==
[INFO 2023/05/13 12:21:13] Connected to Sensor?                false
[INFO 2023/05/13 12:21:13] Kernel driver candidates:
[INFO 2023/05/13 12:21:13] =====================================
[FATAL 2023/05/13 12:21:13] Unable to connect to Sensor.
```

Verify that Sensor is running and check the configured `GRPC_SERVER` address on the Collector pod:

```
kubectl -n stackrox get pod <collector_pod_name> -o jsonpath='{.spec.containers[0].env[?(@.name=="GRPC_SERVER")].value}'
```

### 2.2. Unavailability of the Kernel Driver

Collector checks local storage first, then attempts to download a matching driver from Sensor. Example failure logs:

```
Collector Version: 3.15.0
OS: Alpine Linux v3.16
Kernel Version: 5.15.82-0-virt
Starting StackRox Collector...
[INFO 2023/05/30 12:00:33] Hostname: 'alpine'
[INFO 2023/05/30 12:00:33] User configured collection-method=ebpf
[INFO 2023/05/30 12:00:33] Afterglow is enabled
[INFO 2023/05/30 12:00:33] Sensor configured at address: sensor.stackrox.svc:443
[INFO 2023/05/30 12:00:33] Attempting to connect to Sensor
[INFO 2023/05/30 12:00:33] Successfully connected to Sensor.
[INFO 2023/05/30 12:00:33] Module version: 2.5.0-rc1
[INFO 2023/05/30 12:00:33] Config: collection_method:0, useChiselCache:1, scrape_interval:30, turn_off_scrape:0, hostname:alpine, processesListeningOnPorts:1, logLevel:INFO
[INFO 2023/05/30 12:00:33] Attempting to find eBPF probe - Candidate versions:
[INFO 2023/05/30 12:00:33]   collector-ebpf-5.15.82-0-virt.o
[INFO 2023/05/30 12:00:33] Attempting to download collector-ebpf-5.15.82-0-virt.o
[INFO 2023/05/30 12:00:33] Attempting to download kernel object from https://sensor.stackrox.svc:443/kernel-objects/2.5.0/collector-ebpf-5.15.82-0-virt.o.gz
[INFO 2023/05/30 12:00:33] HTTP Request failed with error code 404
[WARNING 2023/05/30 12:02:03] Attempted to download collector-ebpf-5.15.82-0-virt.o.gz 90 time(s)
[WARNING 2023/05/30 12:02:03] Failed to download from collector-ebpf-5.15.82-0-virt.o.gz
[WARNING 2023/05/30 12:02:03] Unable to download kernel object collector-ebpf-5.15.82-0-virt.o to /module/collector-ebpf.o.gz
[WARNING 2023/05/30 12:02:03] No suitable kernel object downloaded for collector-ebpf-5.15.82-0-virt.o
[ERROR 2023/05/30 12:02:03] Failed to initialize collector kernel components.
[INFO 2023/05/30 12:02:03] == Collector Startup Diagnostics: ==
[INFO 2023/05/30 12:02:03] Connected to Sensor?                true
[INFO 2023/05/30 12:02:03] Kernel driver candidates:
[INFO 2023/05/30 12:02:03]   collector-ebpf-5.15.82-0-virt.o (unavailable)
[INFO 2023/05/30 12:02:03] =====================================
[FATAL 2023/05/30 12:02:03] Failed to initialize collector kernel components.
```

A `404` response indicates no driver is available for the node's kernel, leading to `CrashLoopBackOff`. Check the supported kernel versions list for compatibility.

### 2.3. Failing to Load the Kernel Driver

If downloading succeeds but loading fails, inspect the logs for BPF or verifier errors:

```
[INFO 2023/05/13 14:25:13] Hostname: 'hostname'
[...]
[INFO 2023/05/13 14:25:13] Successfully downloaded and decompressed /module/collector.o
[...]
-- BEGIN PROG LOAD LOG --
[...]
-- END PROG LOAD LOG --
[WARNING 2023/05/13 14:25:13] libscap: bpf_load_program() event=tracepoint/syscalls/sys_enter_chdir: Operation not permitted
[ERROR 2023/05/13 14:25:13] Failed to setup collector-ebpf-6.2.0-20-generic.o
[ERROR 2023/05/13 14:25:13] Failed to initialize collector kernel components.
[INFO 2023/05/13 14:25:13] == Collector Startup Diagnostics: ==
[INFO 2023/05/13 14:25:13] Connected to Sensor?                true
[INFO 2023/05/13 14:25:13] Kernel driver candidates:
[INFO 2023/05/13 14:25:13]   collector-ebpf-6.2.0-20-generic.o (available)
[INFO 2023/05/13 14:25:13] =====================================
[FATAL 2023/05/13 14:25:13] Failed to initialize collector kernel components.
```

If you hit a driver-load failure like this, report it to RHACS support or file a GitHub issue with the startup diagnostics.

## Legal Notice

Copyright © 2024 Red Hat, Inc. Licensed under Creative Commons Attribution-Share Alike 3.0 Unported (`CC-BY-SA`). See the original Red Hat documentation for full trademark and licensing terms.


---

Originally written for Red Hat product documentation. Copyright Red Hat, Inc. Reproduced here as a writing sample.

[&larr; Back to Troubleshooting guide](./) &nbsp;|&nbsp; [All writing samples](../../)
