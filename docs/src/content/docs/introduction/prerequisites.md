---
title: Prerequisites
description: Prerequisites for vJailbreak
---

For frequently asked questions, see [FAQ](../faq/).

## VDDK requirements

VDDK is required only if you plan to use the **Standard** storage copy method.
**vJailbreak Accelerated Copy** and **Storage Accelerated Copy** do not require VDDK.

:::note
VMware's public VDDK download pages are currently unavailable. If you do not already have a VDDK
package, use vJailbreak Accelerated Copy or Storage Accelerated Copy instead. Both work without
VDDK. As of v0.5.0, vJailbreak Accelerated Copy supports both cold and live (hot) migration.
Storage Accelerated Copy supports cold migration only.
:::

## What access do I need for my vCenter user to be able to perform this migration?

The required privileges depend on which features you use. The base set below is required for all migrations. Additional privileges are listed separately for encrypted VMs, vJailbreak Accelerated Copy and OVA-based Proxy VM deployment.

### Base Privileges (all migrations)

| Privilege | Description |
| --- | --- |
| `Virtual machine.Interaction` privileges: |     |
| `Virtual machine.Interaction.Power Off` | Allows powering off a powered-on virtual machine. This operation powers down the guest operating system. |
| `Virtual machine.Interaction.Power On` | Allows powering on a powered-off virtual machine and resuming a suspended virtual machine. |
| `Virtual machine.Config.ChangeTracking`| Allows enabling or disabling change tracking on a virtual machine. |
| `Virtual machine.Guest operating system management by VIX API` | Allows managing a virtual machine by the VMware VIX API. |
| `Virtual machine.Provisioning` | Note: All `Virtual machine.Provisioning` privileges are required. |
| `Virtual machine.Provisioning.Allow disk access` | Allows opening a disk on a virtual machine for random read and write access. Used mostly for remote disk mounting. |
| `Virtual machine.Provisioning.Allow file access` | Allows operations on files associated with a virtual machine, including VMX, disks, logs, and NVRAM. |
| `Virtual machine.Provisioning.Allow read-only disk access` | Allows opening a disk on a virtual machine for random read access. Used mostly for remote disk mounting. |
| `Virtual machine.Provisioning.Allow virtual machine download` | Allows read operations on files associated with a virtual machine, including VMX, disks, logs, and NVRAM. |
| `Virtual machine.Provisioning.Allow virtual machine files upload` | Allows write operations on files associated with a virtual machine, including VMX, disks, logs, and NVRAM. |
| `Virtual machine.Provisioning.Clone template` | Allows cloning of a template. |
| `Virtual machine.Provisioning.Clone virtual machine` | Allows cloning of an existing virtual machine and allocation of resources. |
| `Virtual machine.Provisioning.Create template from virtual machine` | Allows creation of a new template from a virtual machine. |
| `Virtual machine.Provisioning.Customize guest` | Allows customization of a virtual machine’s guest operating system without moving the virtual machine. |
| `Virtual machine.Provisioning.Deploy template` | Allows deployment of a virtual machine from a template. |
| `Virtual machine.Provisioning.Mark as template` | Allows marking an existing powered-off virtual machine as a template. |
| `Virtual machine.Provisioning.Mark as virtual machine` | Allows marking an existing template as a virtual machine. |
| `Virtual machine.Provisioning.Modify customization specification` | Allows creation, modification, or deletion of customization specifications. |
| `Virtual machine.Provisioning.Promote disks` | Allows promote operations on a virtual machine’s disks. |
| `Virtual machine.Provisioning.Read customization specifications` | Allows reading a customization specification. |
| `Virtual machine.Snapshot management` privileges: |     |
| `Virtual machine.Snapshot management.Create snapshot` | Allows creation of a snapshot from the virtual machine’s current state. |
| `Virtual machine.Snapshot management.Remove Snapshot` | Allows removal of a snapshot from the snapshot history. |
| `Datastore` privileges: |     |
| `Datastore.Browse datastore` | Allows exploring the contents of a datastore. |
| `Datastore.Low level file operations` | Allows performing low-level file operations - read, write, delete, and rename - in a datastore. |
| `Sessions` privileges: |     |
| `Sessions.Validate session` | Allows verification of the validity of a session. |

### Additional privileges required for encrypted VMs

Required only when the source VM uses vSphere VM Encryption.

| Privilege | Purpose |
|---|---|
| `Cryptographer.Access` (**Cryptographic operations > Direct Access**) | Base access to cryptographic operations on the VM |
| `Cryptographer.Decrypt` (**Cryptographic operations > Decrypt**) | Decrypt the VM's disks for read access during migration |

#### `VixDiskLib_Open` token-retrieval failure

**Symptom**: Migration fails during disk open with:

```
Error 1 (Unknown error): Unexpected error when trying to retrieve token for disk
Unable to locate appropriate transport mode
```

**Cause**: Missing `Cryptographer.Access` and/or `Cryptographer.Decrypt` privilege on the migration service account. This is the most common encrypted-VM permissions failure and does not surface as a permissions error in the message text.

**Fix**: Verify the account role includes both `Cryptographer.Access` and `Cryptographer.Decrypt`. Re-check with `govc permissions.ls` against the target VM.

### Additional Privileges: vJailbreak Accelerated Copy Migrations

Required when using the **vJailbreak Accelerated Copy** storage copy method (VMware hot-add). vJailbreak attaches snapshot disks from the source VM to a Proxy VM and detaches them after the NBD copy completes. The controller also adds VMware Paravirtual (PVSCSI) controllers to the Proxy VM when needed, and sets `disk.EnableUUID` on the Proxy VM if it is not already set, which resets the Proxy VM.

| Privilege | Description |
| --- | --- |
| `Virtual machine.Config.AddExistingDisk` | Allows attaching an existing VMDK (snapshot disk) to another virtual machine — used to attach source disks to the Proxy VM. |
| `Virtual machine.Config.RemoveDisk` | Allows removing a disk from a virtual machine — used to detach source disks from the Proxy VM after copy. |
| `Virtual machine.Config.AdvancedConfig` | Allows modifying VM extra config parameters — used to set `disk.EnableUUID = TRUE` on the Proxy VM. |
| `Virtual machine.Config.AddRemoveDevice` | Allows adding or removing devices on a virtual machine — used to add PVSCSI controllers to the Proxy VM. |
| `Virtual machine.Interaction.Reset` | Allows resetting a virtual machine — used to reset the Proxy VM after `disk.EnableUUID` is set, so that the setting takes effect. |

### Additional Privileges: OVA-Based Proxy VM Deployment

Required only when using the **Deploy a new vJailbreak Proxy VM** option in the UI. These privileges are not needed if you register an existing VM as the Proxy VM.

| Privilege | Description |
| --- | --- |
| `vApp.Import` | Allows importing an OVF/OVA package into vCenter — used to deploy the pre-built Proxy VM appliance. |
| `Datastore.AllocateSpace` | Allows allocating disk space on a datastore — used to create the Proxy VM disk files during OVA import. |
| `Virtual machine.Config.AddNewDisk` | Allows adding a new virtual disk to a VM — required during OVA import to create the Proxy VM's disk files. |
| `Network.Assign` | Allows assigning a network to a virtual machine or vApp — used to connect the Proxy VM to the selected portgroup. |
| `Resource.AssignVAppToPool` | Allows assigning a vApp to a resource pool — used to place the deployed Proxy VM in the target compute resource. |
| `Virtual machine.Inventory.Create` | Allows creating a virtual machine in the vCenter inventory — used to register the Proxy VM after OVA import. |
| `Virtual machine.Config.AdvancedConfig` | Allows modifying VM extra config parameters — used to set `disk.EnableUUID = TRUE` on the newly deployed Proxy VM. |

## Understanding VMware NFC Performance Limitations

vJailbreak uses nbdkit to transfer disk data from VMware ESXi hosts via the NFC (Network File Copy) protocol over port 902. It's important to understand the inherent performance characteristics and limitations of VMware's NFC protocol:

### NFC Protocol Characteristics

- **Per-VMDK throughput limit**: NFC is limited to approximately **1 Gbps per VMDK** due to VMware's internal implementation
- **Single-threaded**: NFC operations are single-threaded, limiting performance to what a single thread can achieve
- **Encrypted by default**: NFC traffic is SSL-encrypted, which adds overhead (disabling SSL can improve speed by up to 20% but reduces security)
- **Synchronous operations**: NFC must complete READ/WRITE/CHECK operations sequentially before proceeding
- **Latency-aware throttling**: NFC will automatically throttle when network latency increases

### Impact on vJailbreak Migrations

- **Per-disk transfer speed**: Each VMDK transfers at approximately 1 Gbps (125 MB/s), regardless of available network bandwidth
- **Network saturation**: Multiple parallel VM migrations can saturate network links (e.g., a 10 Gbps link can theoretically support ~10 concurrent VM migrations)
- **Migration time estimation**: Expect transfer times of approximately 8-9 minutes per 100 GB per VMDK

### Recommendations

- Plan migration schedules accounting for the ~1 Gbps per-VMDK limitation
- For VMs with large single disks, migration time will be constrained by NFC throughput rather than network capacity
- Use parallel migrations across multiple VMs to better utilize available network bandwidth
- Monitor network utilization to optimize the number of concurrent migrations
- Consider scheduling large VM migrations during maintenance windows


**References:**
- [Veeam Forum: 1Gbit/s per VMDK Limit](https://forums.veeam.com/vmware-vsphere-f24/1gbit-s-per-vmdk-limit-t66468.html)
- [Broadcom KB: NFC Performance](https://knowledge.broadcom.com/external/article/307001/nfc-performance-is-slow.html)

## What ports do I need to open for vJailbreak to work?
Please refer to the following table for the required ports:

| Port | Protocol | Source | Destination | Purpose |
| --- | --- | --- | --- | --- |
| 443 | TCP | vJailbreak VM and agent nodes | VMware vCenter API endpoint | VMware provider inventory<br><br>Disk transfer authentication |
| 443 | TCP | vJailbreak VM and agent nodes | VMware ESXi hosts | Standard Copy: disk transfer authentication<br><br>vJailbreak Accelerated Copy: OVA upload when you use **Deploy a new vJailbreak Proxy VM** |
| 902 | TCP | vJailbreak VM and agent nodes | VMware ESXi hosts | Standard Copy only: disk transfer data copy via NFC protocol (see NFC limitations above) |
| 22 | TCP | vJailbreak VM and agent nodes | Proxy VM | vJailbreak Accelerated Copy only: SSH control of the Proxy VM |
| 10809–11808 (default) | TCP | vJailbreak VM and agent nodes | Proxy VM | vJailbreak Accelerated Copy only: `qemu-nbd` disk transfer (one port per disk copied in parallel). As of v0.6.0, the range is configurable; see [vJailbreak Settings](../../guides/how-to/vjailbreak_settings/) |
| 22 | TCP | vJailbreak VM and agent nodes | ESXi hosts (management IP of `vmk0`) | Storage Accelerated Copy only: SSH to run `esxcli` and `vmkfstools` |
| 443 | TCP | vJailbreak VM and agent nodes | Storage array management | Storage Accelerated Copy only: array API (Pure, NetApp cluster management LIF, Hitachi, HPE Primera / Alletra). Hitachi and HPE ports are configurable. |
| 8080 | TCP | vJailbreak VM and agent nodes | Storage array management | Storage Accelerated Copy only: HPE 3PAR StoreServ WSAPI |
| 5392 | TCP | vJailbreak VM and agent nodes | Storage array management | Storage Accelerated Copy only: HPE Nimble / Alletra 5000 / 6000 REST API |
| 3260 or FC | TCP / FC | ESXi hosts | Storage array target ports | Storage Accelerated Copy only: iSCSI or Fibre Channel path to the **target** location on the array |

Migration pods use the host network of the node they run on, so this traffic can come from the vJailbreak VM or from any agent node added by [scaling](../../guides/how-to/scaling/).

Storage Accelerated Copy has further requirements on ESXi, the SAN fabric, the storage array and PCD Cinder. See [Storage Accelerated Copy Requirements](../../concepts/storage-accelerated-copy-requirements/).


## What network connectivity do I need for vJailbreak?

During normal migration operations, vJailbreak requires connectivity to vCenter, ESXi hosts and the OpenStack API, plus the Proxy VM or the storage array when you use vJailbreak Accelerated Copy or Storage Accelerated Copy. The additional endpoints listed below are needed only when **installing or upgrading vJailbreak** itself.

### Required for Migration (always)

The vJailbreak VM and any agent nodes must be able to reach:

- **vCenter and ESXi hosts** — for VM inventory (port 443); with Standard Copy, disk transfer authentication and NFC data copy (ports 443 and 902); and port 443 to the ESXi host when you deploy a new Proxy VM from vJailbreak
- **Proxy VM** (vJailbreak Accelerated Copy only) — SSH (port 22) and `qemu-nbd` (ports 10809–11808 by default)
- **ESXi hosts over SSH and the storage array management endpoint** (Storage Accelerated Copy only) — see the ports table above
- **OpenStack API endpoints** — for creating volumes, networks, and VM resources at the destination
- **ICMP (ping) access to guest VM IPs** — for post-migration health checks, if they are enabled
- **Health-check endpoints on migrated guest VMs** — over user-defined HTTP/HTTPS ports, if health checks are enabled

### Required for Installation and Upgrades Only

The following endpoints are accessed during first-time installation or when upgrading vJailbreak. They are **not** required during normal migration operations:

- **Virtio ISO download source** (for Windows driver injection):
  - [https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/archive-virtio/virtio-win-0.1.271-1/virtio-win-0.1.271.iso](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/archive-virtio/virtio-win-0.1.271-1/virtio-win-0.1.271.iso) (virtio-win 0.1.271, as of v0.6.0)
  - [https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/archive-virtio/virtio-win-0.1.204-1/virtio-win-0.1.204.iso](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/archive-virtio/virtio-win-0.1.204-1/virtio-win-0.1.204.iso) (virtio-win 0.1.204, for Windows Server 2012 / 2012 R2 guests)
- **Cloud-init certificate endpoints**
- **External tooling sources**:
  - [https://raw.githubusercontent.com/prometheus-operator/prometheus-operator/main/bundle.yaml](https://raw.githubusercontent.com/prometheus-operator/prometheus-operator/main/bundle.yaml)
  - [https://github.com/cert-manager/cert-manager/releases/download/v1.16.1/cert-manager.yaml](https://github.com/cert-manager/cert-manager/releases/download/v1.16.1/cert-manager.yaml)
- **K3s installation sources**:
  - [https://get.k3s.io](https://get.k3s.io)
  - [https://github.com/k3s-io/k3s](https://github.com/k3s-io/k3s)
  - [https://update.k3s.io](https://update.k3s.io)
  - [https://github.com/rancher/k3s-root](https://github.com/rancher/k3s-root)
- **Helm chart repository for NGINX ingress**:
  - [https://kubernetes.github.io/ingress-nginx](https://kubernetes.github.io/ingress-nginx)
- **Container registries** — for K3s, vJailbreak components (controller, UI), Prometheus, Grafana, CoreDNS, NGINX ingress, exporters:
  - [https://docker.io](https://docker.io)
  - [https://ghcr.io](https://ghcr.io)
  - [https://quay.io](https://quay.io)
  - [https://registry.k8s.io](https://registry.k8s.io)




## Required Ingress Rules for Kubernetes Node with Kubelet, Metrics Server, and Prometheus

| **Component**      | **Port**  | **Protocol** | **Source** | **Purpose** |
|--------------------|----------|-------------|------------|-------------|
| **Kubelet API**    | 10250   | TCP         | Control Plane / Prometheus | Health checks, logs, metrics |
| **Kubelet Read-Only (Optional)** | 10255 | TCP | Internal Only | Deprecated but might be used in some cases |
| **Metrics Server** | 4443    | TCP         | Internal Cluster | K8s resource metrics (`kubectl top`) |
| **Prometheus**     | 9090    | TCP         | Internal Cluster / Monitoring Server | Prometheus UI and API |
| **Node Exporter** (if used) | 9100 | TCP | Prometheus | Node-level metrics |
| **cAdvisor (Optional)** | 4194 | TCP | Internal Cluster / Prometheus | Container metrics collection |