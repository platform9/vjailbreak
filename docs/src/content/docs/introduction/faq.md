---
title: FAQ
description: Frequently asked questions
---

## What should I do if I cannot download VDDK?

VMware's public VDDK download pages are currently unavailable. VDDK is only required for the
**Standard** storage copy method.

**vJailbreak Accelerated Copy** and **Storage Accelerated Copy** do not require VDDK and can be
used immediately:

- [vJailbreak Accelerated Copy](../../concepts/vjailbreak-accelerated-copy/): works with any
  datastore; supports cold and, as of v0.5.0, live (hot) migration. Live migration uses Changed
  Block Tracking (CBT) on the source VM
- [Storage Accelerated Copy](../../concepts/storage-accelerated-copy/): requires a supported
  storage array (Pure Storage, NetApp, Hitachi Vantara, HPE 3PAR / Primera / Alletra, or HPE Nimble / Alletra 5000 / 6000); cold migration only

## Are IPs and MAC addresses persisted?
Yes, if your OpenStack network has a valid subnet range that allows the IP to be allocated, vJailbreak will create a port with the same MAC address and IP address as the source VM.

## Are network interface names persisted?
Yes, vJailbreak can preserve network interface names during migration.

To enable this behavior, select **Persist source network interfaces** in the migration form under **Migration Options**.

Read more in [Migration Options](../../concepts/migration-options/#persist-source-network-interfaces).

## What OS versions are supported?
vJailbreak converts guests with `virt-v2v-in-place`, so the guest OS must be one that virt-v2v can convert. You can find a detailed list of them [here](https://libguestfs.org/virt-v2v-support.1.html#guests). In addition:

- vJailbreak migrates only VMs whose OS family is Windows or Linux. VMs whose OS family is unknown are skipped, and VMs with any other OS family are not migrated.
- 32-bit operating systems are not supported.

See [Compatibility](../../reference/compatibility/) for the versions that have been tested.

## Do I need to perform any manual steps to remove VMware Tools?
No. Leave the **Remove VMware Tools** option enabled in the migration form (it is on by default). vJailbreak then removes VMware Tools with its own scripts: on Windows, an offline cleanup during conversion and a script on the migrated VM's first boot; on Linux, a script on first boot. Some artifacts can remain afterwards; see [VMware Residual Artifacts](../../guides/troubleshooting/vmware_residual_artifacts/).

## Do I need to perform any manual steps to install drivers for Linux and Windows VMs?
No, vJailbreak will install them for you. For Windows, vJailbreak selects the VirtIO driver version automatically: Windows Server 2012 and 2012 R2 guests use the bundled [virtio-win 0.1.204](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/archive-virtio/virtio-win-0.1.204-1/virtio-win-0.1.204.iso), and other Windows versions use virtio-win 0.1.271. To use a different virtio-win version, replace the bundled ISO; see [VirtIO drivers](../../guides/how-to/virtio_doc/).

## Why does the conversion step take time?
The delay is typically not because a single script is slow. The overall conversion process includes OS-level changes that take time, such as installing VirtIO drivers, removing old hypervisor drivers, and (for Windows guests) performing registry changes.

The helper scripts that apply static changes (for example, writing mount persistence entries to `/etc/fstab`) are simple and usually complete quickly.

Conversion time depends heavily on your infrastructure performance (especially CPU) and VM-specific factors, including the guest OS and root disk size.

## Why does nbdcopy fail during disk copy?
If this issue is seen, most of the time it is a DNS/name-resolution problem. Debug logs typically show DNS resolution errors when vJailbreak tries to connect to an ESXi host.

Error signature:
```text
failed to run nbdcopy: <reason>: ...
```

As of v0.4.8, the reason from the disk-copy debug log is included in the error, for example `Name or service not known` or `Host address lookup for server ... failed` for a DNS problem. Before v0.4.8, the error reads only `failed to run nbdcopy: exec: already started`. See [nbdcopy fails during disk copy](../../guides/troubleshooting/nbdcopy-fails-after-vm-moved-esxi-host/).

See: [Debug Logs](../../guides/troubleshooting/debuglogs/).

## What to do when virt-v2v fails with `rename: /sysroot/etc/resolv.conf ... Operation not permitted`?

The conversion fails because `/etc/resolv.conf` is marked **immutable** inside the source VM. `virt-v2v` cannot rename or replace immutable files during guest filesystem conversion.

**Quick fix**: Inside the source VM, remove the immutable attribute before migrating:

```bash
chattr -i /etc/resolv.conf
```

For the full symptom description, root cause analysis, and verification steps, see: [virt-v2v fails: rename /sysroot/etc/resolv.conf Operation not permitted](../../guides/troubleshooting/troubleshooting/#virt-v2v-fails-rename-sysrootetcresolvconf-operation-not-permitted).

## How does vJailbreak handle flavors of the VM in the target OpenStack environment?

vJailbreak provides users the flexibility to assign desired OpenStack flavors to virtual machines during the migration setup. If the user specifies a flavor in the migration form, vJailbreak will honor that choice during provisioning on the target OpenStack environment. When migrating via CLI/kubectl, the same explicit choice can be made by setting `spec.targetFlavorId` on the VM's `VMwareMachine` custom resource — see [Explicitly select the target OpenStack flavor](../../guides/cli-api/migrating_using_cli_and_kubectl/#optional-explicitly-select-the-target-openstack-flavor).

If no flavor is explicitly chosen, vJailbreak automatically selects the most appropriate flavor based on the VM's resource requirements (we always try to find the exact match, if not the next best match). In cases where no suitable flavor is found, the UI will display a warning. If the user proceeds despite the warning, the migration will fail with a clear error message indicating that a compatible flavor could not be found.

### Hotplug Flavor Support

vJailbreak supports migrating VMs to OpenStack flavors that have **hotplug** CPU and RAM enabled. Hotplug allows live resize of vCPUs and memory without powering off the VM after migration.

vJailbreak treats any flavor with **0 vCPUs and 0 RAM** as a hotplug base flavor. To use hotplug after migration:

1. **On Platform9 Private Cloud Director (PCD)**: a hotplug base flavor named `hotplug` is available by default. While triggering the migration, simply select the `hotplug` flavor for the VMs that should support live resize.

2. **On other OpenStack environments**: ask your administrator for a flavor with 0 vCPUs and 0 RAM, and select it in the migration form.

3. After migration completes, resize the VM to add or remove vCPUs and RAM without a reboot.

When a hotplug base flavor (0 vCPU, 0 RAM — such as PCD's default `hotplug` flavor) is assigned, vJailbreak sets the VM's hotplug metadata at creation time: the current values (`HOTPLUG_CPU`, `HOTPLUG_MEMORY`) match the source VM, and the maximum values (`HOTPLUG_CPU_MAX`, `HOTPLUG_MEMORY_MAX`) are set to **twice** the source VM's vCPU and memory. This gives every migrated VM room to live-resize up to 2x its original size. Hotplug metadata cannot be changed after the VM is created.

:::note
Standard flavors without hotplug extra specs require a VM power-off for resize. See [Known Limitations: Hotplug Flavor Requirements](../../reference/known-limitations/#hotplug-flavor-requirements) for details on flavor prerequisites and the metadata reference.
:::

## Can vJailbreak migrate VMs running Docker Engine?
Yes, vJailbreak can migrate VMs running Docker Engine without any issues. vJailbreak performs VM-level migration and is agnostic to the workloads running inside the VM. Docker Engine is simply software running on the guest operating system, and the migration process handles it like any other application.

## Can vJailbreak migrate VMs that are part of a Kubernetes cluster?
Yes, you can migrate VMs that are part of a Kubernetes cluster. However, it's important to understand that vJailbreak operates purely as a VM migration tool and has no awareness of Kubernetes components or distributed applications running on the VM.

Users are responsible for taking the necessary steps to ensure no disruption to applications and the distributed architecture of Kubernetes. This may include draining nodes, managing pod scheduling, and coordinating the migration with cluster operations. vJailbreak is not responsible for managing any workload-specific concerns.

## Can vJailbreak migrate Kubernetes Persistent Volume Claims (PVCs)?
No, vJailbreak does not migrate PVCs. PVCs are Kubernetes constructs managed by CSI drivers and storage backends. vJailbreak has no visibility into these workload-level abstractions.

vJailbreak migrates virtual machines along with the disks that are **currently attached** to those VMs at the time of migration. Any storage managed by Kubernetes (such as PVCs) must be handled separately using Kubernetes-native tools or storage migration solutions.

## Can vJailbreak migrate VMs running Docker Swarm clusters?
Yes, vJailbreak can migrate VMs that are part of a Docker Swarm cluster. However, the same principles apply as with any distributed workload: vJailbreak performs VM-level migration and does not manage workload-specific concerns.

Users must take appropriate precautions for Docker Swarm, such as draining nodes, managing service placement, and ensuring cluster quorum is maintained during migration. vJailbreak does not inspect or manage what is running inside the VM.


## How do I migrate a Windows VM with Group Policy (GPO) applied?

GPO settings can block driver injection and registry changes that vJailbreak performs during conversion. The migration may succeed but produce a VM that fails to boot or has missing drivers.

See the [GPO Migration Guide](../../guides/how-to/gpo_migration/) for steps to disable the restrictive device installation policies, or remove local Group Policy, before migration.

## How do I migrate a VM with vTPM (Virtual Trusted Platform Module) enabled?

VMs with vTPM and Virtualization-Based Security (VBS) enabled require special handling. Before migration, back up any BitLocker recovery keys and fully decrypt the guest disks, then disable VBS and remove the vTPM on the source VM. To attach a new vTPM to the destination VM, select a vJailbreak profile with the TPM image metadata (`hw_tpm_version`, `hw_tpm_model`) and a flavor with `hw:tpm_secret_security=deployment` during migration.

See the [vTPM Migration Guide](../../guides/how-to/vtpm_migration/) for step-by-step instructions.
