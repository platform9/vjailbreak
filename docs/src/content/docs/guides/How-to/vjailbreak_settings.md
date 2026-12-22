---
title: "Use vJailbreak Settings"
description: "How to modify global settings for vJailbreak using the vjailbreak-settings ConfigMap"
---

The vjailbreak-settings ConfigMap provides a centralized way to customize and override default settings in the vJailbreak system. This guide shows you how to use this ConfigMap effectively.

## Overview

The vjailbreak-settings ConfigMap allows you to:
- Override system-wide default values
- Enable or disable optional features
- Configure global system behaviors
- Set resource limits and operational parameters

## Checking for the ConfigMap

In vJailbreak v0.3.0 and above, the `vjailbreak-settings` ConfigMap should already exist in your cluster. If it doesn't exist, you're likely using an older version and should upgrade to v0.3.0 or above.

To check if the ConfigMap exists:

```bash
kubectl get configmap vjailbreak-settings -n migration-system
```

If you receive an error that the ConfigMap doesn't exist, please upgrade your vJailbreak installation to the latest version.

## Available Settings

The vjailbreak-settings ConfigMap supports the following settings. **Default Value** is the value the appliance ships with. If a key is missing from the ConfigMap, vJailbreak falls back to a built-in value, which differs from the shipped value for `AUTO_FSTAB_UPDATE` (`false`), `CLEANUP_VOLUMES_AFTER_CONVERT_FAILURE` (`true`), `VCENTER_SCAN_CONCURRENCY_LIMIT` (`100`), `VOLUME_AVAILABLE_WAIT_INTERVAL_SECONDS` (`5`), `V2V_HELPER_POD_MEMORY_REQUEST` (`1Gi`) and `V2V_HELPER_POD_MEMORY_LIMIT` (`3Gi`).

| Setting | Description | Default Value | Example Values |
|---------|-------------|---------------|---------------|
| `ALLOW_MANUAL_PROXY_ONBOARDING` | Shows the **Register an existing VM** option when you add a vJailbreak Proxy VM. When `false`, only **Deploy a new vJailbreak Proxy VM** is available. Not in the shipped ConfigMap; set it in **Global Settings** (**Allow Manual Proxy Onboarding**) | `false` | `true`, `false` |
| `AUTO_FSTAB_UPDATE` | Automatically update fstab during migration | `true` | `true`, `false` |
| `AUTO_PXE_BOOT_ON_CONVERSION` | Automatically configure PXE boot during conversion | `false` | `true`, `false` |
| `CHANGED_BLOCKS_COPY_ITERATION_THRESHOLD` | Number of iterations to copy changed blocks during hot migration | `20` | Any positive integer |
| `CLEANUP_PORTS_AFTER_MIGRATION_FAILURE` | Automatically clean up OpenStack ports after migration failure | `false` | `true`, `false` |
| `CLEANUP_VOLUMES_AFTER_CONVERT_FAILURE` | Automatically clean up OpenStack volumes after conversion failure | `false` | `true`, `false` |
| `DEFAULT_MIGRATION_METHOD` | Default method for VM migration | `cold` | `hot` (migrate while VM is running), `cold` (power off VM before migration) |
| `DEFAULT_NETWORK_PERSISTENCE` | Default value of **Persist source network interfaces** in the migration form | `false` | `true`, `false` |
| `DEPLOYMENT_NAME` | Name of the vJailbreak deployment | `vJailbreak` | Any string |
| `NTP_SERVERS` | NTP servers the appliance synchronizes against. | Empty (default public pools) | Space-separated hostnames or IPv4 addresses (e.g., `ntp1.corp.local ntp2.corp.local`) |
| `OPENSTACK_CREDS_REQUEUE_AFTER_MINUTES` | Interval in minutes to requeue OpenStack credentials validation | `60` | Any positive integer |
| `PERIODIC_SYNC_INTERVAL` | Interval for periodic sync during admin cutover | `1h` | Duration format (e.g., `30m`, `1h`, `2h`) |
| `PERIODIC_SYNC_MAX_RETRIES` | Maximum number of retries for periodic sync | `3` | Any positive integer |
| `PERIODIC_SYNC_RETRY_CAP` | Maximum duration to retry periodic sync | `3h` | Duration format (e.g., `1h`, `3h`, `6h`) |
| `POPULATE_VMWARE_MACHINE_FLAVORS` | Automatically populate flavor recommendations for VMware machines | `true` | `true`, `false` |
| `PRESERVE_IPV6` | Default for **Preserve IPv6** (Beta): migrate guest IPv6 addresses with the same rules as IPv4. Each migration can override it. See [IPv6 Migration](../ipv6-migration/) | `false` | `true`, `false` |
| `PROXY_VM_OVA_URL` | URL of the OVA template used to deploy a vJailbreak Proxy VM | `https://vjailbreak-dev.s3.us-west-2.amazonaws.com/hot-add/ha-proxy-vm.ova` | Any URL |
| `TIMEZONE` | System time zone of the vJailbreak appliance. | Empty (UTC) | IANA time zone (e.g., `Asia/Calcutta`, `America/New_York`) |
| `VALIDATE_RDM_OWNER_VMS` | Validates that all VMs linked to an RDM disk are migrated in a single migration plan | `true` | `true`, `false` |
| `VCENTER_LOGIN_RETRY_LIMIT` | Number of retries for vCenter login attempts | `5` | Any positive integer |
| `VCENTER_SCAN_CONCURRENCY_LIMIT` | Maximum number of vCenter VMs to scan concurrently | `10` | Any positive integer |
| `VDDK_REQUIRED` | If `true`, users are sent to the VDDK upload page until VDDK is present; if `false`, VDDK is optional | `false` | `true`, `false` |
| `VM_ACTIVE_WAIT_INTERVAL_SECONDS` | Interval to wait for VM to become active (in seconds) | `20` | Any positive integer |
| `VM_ACTIVE_WAIT_RETRY_LIMIT` | Number of retries to wait for VM to become active | `15` | Any positive integer |
| `VMWARE_CREDS_REQUEUE_AFTER_MINUTES` | Interval in minutes to requeue VMware credentials validation | `60` | Any positive integer |
| `VOLUME_AVAILABLE_WAIT_INTERVAL_SECONDS` | Interval to wait for volume to become available (in seconds) | `10` | Any positive integer |
| `VOLUME_AVAILABLE_WAIT_RETRY_LIMIT` | Number of retries to wait for volume to become available | `15` | Any positive integer |
| `HOT_ADD_PORT_RANGE_START` | As of v0.6.0, the first TCP port (inclusive) that `qemu-nbd` may use on the vJailbreak Proxy VM. Also set in the UI as **Proxy VM Port Range** on the **Advanced** tab of **Global Settings** | `10809` | 1024–65535 |
| `HOT_ADD_PORT_RANGE_END` | As of v0.6.0, the last TCP port (inclusive) that `qemu-nbd` may use on the vJailbreak Proxy VM. The range must span at least 100 ports | `11808` | 1024–65535, not lower than the start port |
| `HTTP_TIMEOUT_SECONDS` | Timeout in seconds for HTTP requests made by vJailbreak. Also set in the UI as **HTTP Timeout (seconds)** on the **Intervals** tab of **Global Settings**. As of v0.7.0, also applies to migration pods (v2v-helper), including the storage array clients they use. See the note below the table | `30` | Any positive integer |
| `V2V_HELPER_POD_CPU_REQUEST` | CPU request for v2v-helper migration pods | `1000m` | Kubernetes CPU quantity (e.g., `500m`, `2000m`) |
| `V2V_HELPER_POD_CPU_LIMIT` | CPU limit for v2v-helper migration pods | `2000m` | Kubernetes CPU quantity |
| `V2V_HELPER_POD_MEMORY_REQUEST` | Memory request for v2v-helper migration pods | `2Gi` | Kubernetes memory quantity (e.g., `512Mi`, `2Gi`) |
| `V2V_HELPER_POD_MEMORY_LIMIT` | Memory limit for v2v-helper migration pods | `5Gi` | Kubernetes memory quantity |
| `LOG_RETENTION_HOURS` | As of v0.5.0, hours to retain per-migration debug logs on the vJailbreak node before the sync-daemon deletes them | `24` | Any integer ≥ 24 (lower values are clamped up to 24) |
| `V2V_HELPER_POD_EPHEMERAL_STORAGE_REQUEST` | Ephemeral storage request for v2v-helper migration pods | `3Gi` | Kubernetes storage quantity (e.g., `5Gi`, `20Gi`) |
| `V2V_HELPER_POD_EPHEMERAL_STORAGE_LIMIT` | Ephemeral storage limit for v2v-helper migration pods | `3Gi` | Kubernetes storage quantity |

:::note
As of v0.7.0, `HTTP_TIMEOUT_SECONDS` also applies to migration pods (v2v-helper), including the storage array clients they use. For storage array calls made during a migration:
- Hitachi Vantara, HPE 3PAR and HPE Nimble always use at least 60 seconds. A higher value raises their timeout; a lower one has no effect.
- NetApp follows the setting.
- Pure Storage is not affected.

Storage array credential validation is not affected. It always uses the default timeout (30 seconds, or 60 seconds for Hitachi Vantara and HPE).

The value is read when a migration pod is created. Migrations already running keep the old timeout; new or retried migrations use the new one.
:::

## Modifying Settings

You can modify the ConfigMap to change settings using one of the following methods:

### Method 1: Edit with kubectl

```bash
kubectl edit configmap vjailbreak-settings -n migration-system
```

Then add or modify the data values as needed. As of v0.6.0, the appliance ships with these values:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: vjailbreak-settings
  namespace: migration-system
data:
  AUTO_FSTAB_UPDATE: "true"
  AUTO_PXE_BOOT_ON_CONVERSION: "false"
  CHANGED_BLOCKS_COPY_ITERATION_THRESHOLD: "20"
  CLEANUP_PORTS_AFTER_MIGRATION_FAILURE: "false"
  CLEANUP_VOLUMES_AFTER_CONVERT_FAILURE: "false"
  DEFAULT_MIGRATION_METHOD: "cold"
  DEFAULT_NETWORK_PERSISTENCE: "false"
  DEPLOYMENT_NAME: "vJailbreak"
  HOT_ADD_PORT_RANGE_END: "11808"
  HOT_ADD_PORT_RANGE_START: "10809"
  HTTP_TIMEOUT_SECONDS: "30"
  LOG_RETENTION_HOURS: "24"
  NTP_SERVERS: ""
  OPENSTACK_CREDS_REQUEUE_AFTER_MINUTES: "60"
  PERIODIC_SYNC_INTERVAL: "1h"
  PERIODIC_SYNC_MAX_RETRIES: "3"
  PERIODIC_SYNC_RETRY_CAP: "3h"
  POPULATE_VMWARE_MACHINE_FLAVORS: "true"
  PROXY_VM_OVA_URL: "https://vjailbreak-dev.s3.us-west-2.amazonaws.com/hot-add/ha-proxy-vm.ova"
  TIMEZONE: ""
  V2V_HELPER_POD_CPU_LIMIT: "2000m"
  V2V_HELPER_POD_CPU_REQUEST: "1000m"
  V2V_HELPER_POD_EPHEMERAL_STORAGE_LIMIT: "3Gi"
  V2V_HELPER_POD_EPHEMERAL_STORAGE_REQUEST: "3Gi"
  V2V_HELPER_POD_MEMORY_LIMIT: "5Gi"
  V2V_HELPER_POD_MEMORY_REQUEST: "2Gi"
  VALIDATE_RDM_OWNER_VMS: "true"
  VCENTER_LOGIN_RETRY_LIMIT: "5"
  VCENTER_SCAN_CONCURRENCY_LIMIT: "10"
  VDDK_REQUIRED: "false"
  VM_ACTIVE_WAIT_INTERVAL_SECONDS: "20"
  VM_ACTIVE_WAIT_RETRY_LIMIT: "15"
  VMWARE_CREDS_REQUEUE_AFTER_MINUTES: "60"
  VOLUME_AVAILABLE_WAIT_INTERVAL_SECONDS: "10"
  VOLUME_AVAILABLE_WAIT_RETRY_LIMIT: "15"
```

### Method 2: Using kubectl patch

You can modify individual settings without editing the entire ConfigMap:

```bash
kubectl patch configmap -n migration-system vjailbreak-settings --type merge -p '{"data":{"VM_ACTIVE_WAIT_INTERVAL_SECONDS":"30","VM_ACTIVE_WAIT_RETRY_LIMIT":"20"}}'
```

### Method 3: From a file

:::caution
The appliance creates this ConfigMap with `kubectl apply`, so applying a file that leaves out any of the shipped keys removes those keys from the ConfigMap. Each removed setting then falls back to its built-in default, which can differ from the value the appliance ships with (for example, the v2v-helper memory request and limit). Always include **every** setting in the file. Check your current values first with `kubectl get configmap vjailbreak-settings -n migration-system -o yaml`, so you don't revert settings changed earlier, for example on the **Global Settings** page.
:::

Create a file that contains every setting, then change the values you need. As of v0.6.0, the appliance ships with these settings:

```bash
cat > vjailbreak-settings.yaml << EOF
apiVersion: v1
kind: ConfigMap
metadata:
  name: vjailbreak-settings
  namespace: migration-system
data:
  AUTO_FSTAB_UPDATE: "true"
  AUTO_PXE_BOOT_ON_CONVERSION: "false"
  CHANGED_BLOCKS_COPY_ITERATION_THRESHOLD: "20"
  CLEANUP_PORTS_AFTER_MIGRATION_FAILURE: "false"
  CLEANUP_VOLUMES_AFTER_CONVERT_FAILURE: "false"
  DEFAULT_MIGRATION_METHOD: "cold"
  DEFAULT_NETWORK_PERSISTENCE: "false"
  DEPLOYMENT_NAME: "vJailbreak"
  HOT_ADD_PORT_RANGE_END: "11808"
  HOT_ADD_PORT_RANGE_START: "10809"
  HTTP_TIMEOUT_SECONDS: "30"
  LOG_RETENTION_HOURS: "24"
  NTP_SERVERS: ""
  OPENSTACK_CREDS_REQUEUE_AFTER_MINUTES: "60"
  PERIODIC_SYNC_INTERVAL: "1h"
  PERIODIC_SYNC_MAX_RETRIES: "3"
  PERIODIC_SYNC_RETRY_CAP: "3h"
  POPULATE_VMWARE_MACHINE_FLAVORS: "true"
  PROXY_VM_OVA_URL: "https://vjailbreak-dev.s3.us-west-2.amazonaws.com/hot-add/ha-proxy-vm.ova"
  TIMEZONE: ""
  V2V_HELPER_POD_CPU_LIMIT: "2000m"
  V2V_HELPER_POD_CPU_REQUEST: "1000m"
  V2V_HELPER_POD_EPHEMERAL_STORAGE_LIMIT: "3Gi"
  V2V_HELPER_POD_EPHEMERAL_STORAGE_REQUEST: "3Gi"
  V2V_HELPER_POD_MEMORY_LIMIT: "5Gi"
  V2V_HELPER_POD_MEMORY_REQUEST: "2Gi"
  VALIDATE_RDM_OWNER_VMS: "true"
  VCENTER_LOGIN_RETRY_LIMIT: "5"
  VCENTER_SCAN_CONCURRENCY_LIMIT: "10"
  VDDK_REQUIRED: "false"
  VM_ACTIVE_WAIT_INTERVAL_SECONDS: "20"
  VM_ACTIVE_WAIT_RETRY_LIMIT: "15"
  VMWARE_CREDS_REQUEUE_AFTER_MINUTES: "60"
  VOLUME_AVAILABLE_WAIT_INTERVAL_SECONDS: "10"
  VOLUME_AVAILABLE_WAIT_RETRY_LIMIT: "15"
EOF

kubectl apply -f vjailbreak-settings.yaml
```

## Settings in Action

### Optimizing Block Copy Operations

To increase the number of iterations for copying changed blocks during hot migrations:

```bash
kubectl patch configmap -n migration-system vjailbreak-settings --type merge -p '{"data":{"CHANGED_BLOCKS_COPY_ITERATION_THRESHOLD":"30"}}'
```

### Adjusting VM Activation Parameters

To increase wait time and retry attempts for VM activation:

```bash
kubectl patch configmap -n migration-system vjailbreak-settings --type merge -p '{"data":{"VM_ACTIVE_WAIT_INTERVAL_SECONDS":"30","VM_ACTIVE_WAIT_RETRY_LIMIT":"20"}}'
```

### Optimizing Scan Performance

To increase the number of concurrent vCenter scan pods:

```bash
kubectl patch configmap -n migration-system vjailbreak-settings --type merge -p '{"data":{"VCENTER_SCAN_CONCURRENCY_LIMIT":"150"}}'
```

### Configuring Periodic Sync for Admin Cutover

To adjust the periodic sync settings for admin cutover migrations:

```bash
kubectl patch configmap -n migration-system vjailbreak-settings --type merge -p '{"data":{"PERIODIC_SYNC_INTERVAL":"30m","PERIODIC_SYNC_MAX_RETRIES":"5","PERIODIC_SYNC_RETRY_CAP":"6h"}}'
```

This configures the system to sync every 30 minutes, with a maximum of 5 retries, and a total retry window of 6 hours.

### Enabling Automatic Cleanup After Failures

To automatically clean up resources after migration failures:

```bash
kubectl patch configmap -n migration-system vjailbreak-settings --type merge -p '{"data":{"CLEANUP_PORTS_AFTER_MIGRATION_FAILURE":"true","CLEANUP_VOLUMES_AFTER_CONVERT_FAILURE":"true"}}'
```

:::note
Enabling automatic cleanup helps prevent resource accumulation after failed migrations, but ensure you have proper logging and monitoring in place to track what gets cleaned up.
:::

### Adjusting Volume Availability Wait Parameters

To increase wait time and retry attempts for volumes to become available:

```bash
kubectl patch configmap -n migration-system vjailbreak-settings --type merge -p '{"data":{"VOLUME_AVAILABLE_WAIT_INTERVAL_SECONDS":"15","VOLUME_AVAILABLE_WAIT_RETRY_LIMIT":"20"}}'
```

### Configuring Credentials Revalidation Intervals

To adjust how frequently credentials are revalidated:

```bash
kubectl patch configmap -n migration-system vjailbreak-settings --type merge -p '{"data":{"OPENSTACK_CREDS_REQUEUE_AFTER_MINUTES":"30","VMWARE_CREDS_REQUEUE_AFTER_MINUTES":"30"}}'
```

### Configuring RDM Disk Validation

To disable the validation that requires all VMs linked to an RDM disk to be migrated in a single migration plan:

```bash
kubectl patch configmap -n migration-system vjailbreak-settings --type merge -p '{"data":{"VALIDATE_RDM_OWNER_VMS":"false"}}'
```

:::note
When `VALIDATE_RDM_OWNER_VMS` is set to `true` (default), the system ensures that all VMs sharing an RDM disk are migrated together in the same migration plan. This prevents potential data consistency issues. Only disable this validation if you understand the implications for your RDM disk configuration.
:::

### Setting Default Migration Method

To set the default migration method for VMs:

```bash
kubectl patch configmap -n migration-system vjailbreak-settings --type merge -p '{"data":{"DEFAULT_MIGRATION_METHOD":"hot"}}'
```

The system supports two migration methods:

- **Hot migration**: Migrates VMs while they are running, minimizing downtime but requiring more coordination and potentially multiple sync iterations to capture changed blocks
- **Cold migration** (default): Powers off the VM before migration, ensuring data consistency but causing downtime during the entire migration process

## Verification

To verify your settings have been applied correctly:

```bash
kubectl get configmap -n migration-system vjailbreak-settings -o yaml
```

## Applying Changes

After you modify settings in the ConfigMap, the settings listed below take effect without a restart. `NTP_SERVERS` and `TIMEZONE` are different: see [Time Settings (NTP and Time Zone)](#time-settings-ntp-and-time-zone).

### Settings That Take Effect Immediately

The following settings are read dynamically at runtime and do not require a controller restart:

- `ALLOW_MANUAL_PROXY_ONBOARDING`
- `AUTO_FSTAB_UPDATE`
- `AUTO_PXE_BOOT_ON_CONVERSION`
- `CHANGED_BLOCKS_COPY_ITERATION_THRESHOLD`
- `CLEANUP_PORTS_AFTER_MIGRATION_FAILURE`
- `CLEANUP_VOLUMES_AFTER_CONVERT_FAILURE`
- `DEFAULT_MIGRATION_METHOD`
- `DEFAULT_NETWORK_PERSISTENCE`
- `DEPLOYMENT_NAME`
- `OPENSTACK_CREDS_REQUEUE_AFTER_MINUTES` (applies from the next scheduled revalidation)
- `PERIODIC_SYNC_INTERVAL`
- `PERIODIC_SYNC_MAX_RETRIES`
- `PERIODIC_SYNC_RETRY_CAP`
- `POPULATE_VMWARE_MACHINE_FLAVORS`
- `PRESERVE_IPV6`
- `PROXY_VM_OVA_URL`
- `VALIDATE_RDM_OWNER_VMS`
- `VCENTER_LOGIN_RETRY_LIMIT`
- `VCENTER_SCAN_CONCURRENCY_LIMIT`
- `VDDK_REQUIRED`
- `VM_ACTIVE_WAIT_INTERVAL_SECONDS`
- `VM_ACTIVE_WAIT_RETRY_LIMIT`
- `VMWARE_CREDS_REQUEUE_AFTER_MINUTES` (applies from the next scheduled revalidation)
- `VOLUME_AVAILABLE_WAIT_INTERVAL_SECONDS`
- `VOLUME_AVAILABLE_WAIT_RETRY_LIMIT`
- `LOG_RETENTION_HOURS` (read directly by the `sync-daemon` DaemonSet, not the controller, on its next 5-minute cleanup cycle)

### Time Settings (NTP and Time Zone)

`NTP_SERVERS` and `TIMEZONE` are not applied to the vJailbreak appliance when the ConfigMap changes. When you change them on the **Global Settings** page, **Save** stores them in the ConfigMap and then applies them to the host. If you change them with `kubectl`, call the apply endpoint as described in [Configure Time Zone and NTP Servers](../ntp_timezone/#configure-from-the-command-line).

### When Changes Take Effect

The settings that take effect without a restart are applied as follows:

- **On-demand access**: Values are read from the ConfigMap when they are needed for an operation
- **New operations**: Changes affect only new operations that start after the ConfigMap is updated
- **In-progress operations**: Running operations continue using the values they initially read
- **No caching**: The system does not cache these values for extended periods, ensuring relatively quick propagation of changes

Typically, your changes will be effective within seconds for any new operations initiated after updating the ConfigMap.

## Best Practices and Considerations

### Testing Recommendations
- Always test configuration changes in a test environment that closely matches your production setup before applying them to production.
- Validate each setting change independently to understand its impact on system behavior.
- Document any changes made to default settings for future reference and troubleshooting.

### Operational Considerations
- Setting changes take effect for new operations and do not affect in-progress tasks.
- The impact of settings varies based on your specific environment (hardware, network, storage configuration).
- Performance-related settings should be adjusted based on your specific infrastructure capabilities.

### Monitoring and Validation
- After changing settings, monitor system behavior to ensure the changes produce the expected results.
- Use vJailbreak logs to verify that settings are being correctly applied.

:::caution
Always select configuration values appropriate for your specific environment. Incorrect settings may negatively impact system performance or stability.
:::
