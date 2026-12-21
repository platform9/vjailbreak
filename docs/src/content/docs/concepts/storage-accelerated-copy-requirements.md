---
title: Storage Accelerated Copy Requirements
description: Everything outside vJailbreak that must be in place for Storage Accelerated Copy, with checks, failure symptoms and a pre-migration checklist
---

This page lists everything **outside vJailbreak** that must be in place for [Storage Accelerated Copy](../storage-accelerated-copy/) to work: network, ESXi hosts, SAN fabric or iSCSI, the storage array, PCD Cinder and the source VMs. For each requirement it explains why it is needed, what fails without it, and how to check it.

Use it before the first migration wave, to prepare the environment, and when a Storage Accelerated Copy migration fails, to find the missing piece. The [pre-migration checklist](#pre-migration-checklist) and the [error table](#error-to-missing-requirement) at the end of the page summarize it.

## How Storage Accelerated Copy uses your environment

For every disk of the VM, vJailbreak:

1. Opens a session to the storage array of the disk's datastore, using the array credentials (ArrayCreds) mapped to that datastore.
2. Connects over SSH to the **ESXi host the VM runs on at copy time**.
3. Creates a **new, empty target volume on the array**, in the location the ArrayCreds point to:
   - Pure Storage: the FlashArray
   - NetApp ONTAP: the **target SVM** and FlexVol configured for the array credentials
   - Hitachi Vantara: the DP pool
   - HPE 3PAR / Primera / Alletra 9000 / Alletra MP: the CPG
   - HPE Nimble / Alletra 5000 / 6000: the pool
4. Imports that volume into PCD Cinder ("manage existing"), using the Cinder backend and volume type of the ArrayCreds.
5. Presents the volume to the ESXi host:
   - Pure Storage: connects it to the existing FlashArray host object
   - NetApp ONTAP: maps it to an igroup on the target SVM
   - Hitachi Vantara and HPE: asks the array's Cinder driver to export it to the ESXi host (`os-initialize_connection`)
6. Rescans the ESXi storage adapters and waits up to **2 minutes** for the new device to appear.
7. Runs `vmkfstools` on the ESXi host to clone the source VMDK into the new device. When the source and target are on the same array, the array copies the data internally (XCOPY).
8. Removes the presentation, attaches the Cinder volume, and continues the migration.

:::caution[The ESXi host must already see the target location]
The target volume is created where the array credentials point, which is **not necessarily** where the source datastore lives. On NetApp, for example, it is created in the SVM that the PCD Cinder backend serves. That can be a different SVM from the one the source datastore is on.

vJailbreak creates the volume and its mapping on the array. It does **not** configure FC zoning, iSCSI discovery, CHAP or ESXi networking. The ESXi host must **already** have a working storage path to the target location.
:::

### Example: the ESXi host cannot see the target SVM

- `esxi01` reaches NetApp SVM `svm-a` over Fibre Channel. The VM's datastore is on `svm-a`.
- The PCD Cinder backend serves SVM `svm-b`, so the array credentials target `svm-b`.
- `esxi01` has **no path to `svm-b`**: it is not zoned to the FC LIFs of `svm-b`, and it has not discovered the iSCSI LIFs of `svm-b`.

The LUN is created on `svm-b`, imported into Cinder and mapped to an igroup without error. The ESXi rescan never finds it, and the copy fails with:

```
target device naa.600a0980... not visible on ESXi: device naa.600a0980... not visible after 2m0s
```

Everything looks correct on the array. What is missing is the path from `esxi01` to `svm-b`. This is the most common cause of Storage Accelerated Copy failures, and most of this page is about preventing it.

## Network reachability from the vJailbreak VM

| Requirement | Why | Failure without it | Check |
|---|---|---|---|
| The array's management API is reachable over HTTPS from the vJailbreak VM (see the ports below) | Used to validate the array credentials, discover datastores, and for every volume operation during the copy | The array credentials show `Validation failed: ...`, or the migration fails with `failed to connect to storage array <host> (ArrayCreds <name>)` | `curl -k https://<array-host>:<port>/` from the vJailbreak VM |
| The ESXi host's **management IP** is reachable on **TCP 22** | Every copy runs `esxcli` and `vmkfstools` over SSH | `failed to connect to ESXi via SSH` | `ssh -i <key> root@<esxi-ip> "esxcli system version get"` |
| vCenter, Keystone, Cinder and Nova APIs reachable | Same as any vJailbreak migration | Credential validation fails | Validate the VMware and PCD credentials |

**Array management ports**

| Array | Endpoint | Default port |
|---|---|---|
| Pure Storage FlashArray | FlashArray management address | 443 |
| NetApp ONTAP | Cluster management LIF (`https://<host>/api`) recommended: vJailbreak reads SVMs, volumes, LUNs and igroups across the cluster, which an SVM management LIF may not allow. | 443 |
| Hitachi Vantara VSP | Configuration Manager REST API | 443, or the **REST Port** set on the array credentials |
| HPE 3PAR / Primera / Alletra 9000 / Alletra MP | WSAPI | 443 on Primera and Alletra; 8080 on 3PAR StoreServ. vJailbreak tries 443, then 8080, unless a **REST Port** is set. |
| HPE Nimble / Alletra 5000 / 6000 | NimbleOS REST API | 5392, or the **REST Port** set on the array credentials |

**Which ESXi IP vJailbreak connects to:** the IP of `vmk0`, or, if `vmk0` has no IP, the first VMkernel adapter of the host. If that IP is not routable from the vJailbreak VM, SSH fails even though vCenter shows the host as healthy.

## ESXi host configuration

| Requirement | Why | Failure without it | Check |
|---|---|---|---|
| **SSH service running** on every ESXi host that may run a source VM | Every copy runs over SSH | `failed to connect to ESXi via SSH` or `failed to test ESXi connection` | vSphere Client → host → **Configure** → **Services** |
| **Root login with the vJailbreak SSH key.** The public key is in `/etc/ssh/keys-root/authorized_keys`, and the private key is configured under **Credentials → ESXi SSH**. See [ESXi SSH Access](../storage-accelerated-copy/#2-esxi-ssh-access). | vJailbreak always logs in as `root` | Same as above | `ssh -i <key> root@<esxi-ip>` |
| Lockdown mode off, or `root` on the exception users list | Lockdown mode blocks direct root SSH | Same as above | Host → **Configure** → **Security Profile** → **Lockdown Mode** |
| **Hardware-accelerated move enabled**: `/DataMover/HardwareAcceleratedMove = 1` (the ESXi default) | Without it, ESXi never offloads the clone to the array | No failure, but the copy runs in software and is **slow**. The migration log warns before the clone starts. | `esxcli system settings advanced list -o /DataMover/HardwareAcceleratedMove` |
| **Every host the VM may run on** is prepared. With DRS, that means every host in the cluster. | vJailbreak uses the host the VM runs on **at copy time** | Any failure on this page, on whichever host the VM happens to be on | Treat these requirements as per cluster, not per host |

## ESXi to target storage visibility

This is the most important section. Each ESXi host must already reach the **target location** described in [How Storage Accelerated Copy uses your environment](#how-storage-accelerated-copy-uses-your-environment), over the protocol the target volume is presented on. Set it up and test it **before** migrating. The [pre-migration checklist](#pre-migration-checklist) includes a smoke test.

### Fibre Channel

| Requirement | Why | Check |
|---|---|---|
| The ESXi HBA WWPNs are **zoned to the target's FC ports** | Without zoning there is no path and no device | Switch zoning configuration; on ESXi, `esxcli storage san fc list` (link state) |
| **NetApp: zone to the FC LIF WWPNs of the target SVM, not to the physical ports.** Each SVM has its own NPIV LIF WWPNs. **Zoning to the LIFs of `svm-a` gives no access to `svm-b`.** NPIV must be enabled on the switches. | ONTAP requires zoning by LIF WWPN ([NetApp FC zoning](https://docs.netapp.com/us-en/ontap/san-config/fibre-channel-fcoe-zoning-concept.html)) | ONTAP: `network interface show -vserver <target-svm> -data-protocol fcp`, then `vserver fcp initiator show -vserver <target-svm>`. The host's WWPNs must be logged in. |
| **NetApp Selective LUN Map:** the target SVM has FC LIFs, zoned to the host, **on the node that owns the target FlexVol or on its HA partner** | By default, ONTAP reports a new LUN only through LIFs on its owning node and that node's HA partner ([Selective LUN Map](https://docs.netapp.com/us-en/ontap/san-admin/selective-lun-map-concept.html)). If the host is zoned only to LIFs on other nodes, the LUN has no paths. | `volume show -vserver <svm> -volume <flexvol> -fields aggregate`, then `storage aggregate show -aggregate <aggr> -fields node`. Compare the node with the LIFs' home nodes. |
| NetApp portsets: if the igroup is bound to a portset, the portset includes LIFs on the reporting nodes that the host reaches | Only LIFs in the portset present the LUN | `lun igroup show -vserver <svm> -fields portset` |
| Pure Storage: ESXi is zoned to the FlashArray's FC target ports on both controllers | | Purity UI → **Health** → **Connections** |
| Hitachi Vantara: ESXi is zoned to the storage ports that the **Hitachi Cinder driver** maps volumes on (`hitachi_target_ports` / `hitachi_compute_target_ports` in the PCD Cinder backend) | On Hitachi, the Cinder driver does the mapping, on its own configured ports. If ESXi is zoned to other ports, the volume never appears. ([Hitachi Cinder driver](https://docs.openstack.org/cinder/latest/configuration/block-storage/drivers/hitachi-vsp-driver.html)) | Compare the backend's port list with the ESXi zoning |
| HPE 3PAR family and HPE Nimble: ESXi is zoned to the array target ports the **HPE Cinder driver** exports volumes on | On HPE arrays, the Cinder driver does the mapping | Compare the backend configuration with the ESXi zoning |

### iSCSI

| Requirement | Why | Check |
|---|---|---|
| An iSCSI adapter (software or hardware) is enabled on ESXi | | `esxcli iscsi adapter list` |
| **The target portals are in the ESXi dynamic discovery (Send Targets) list**, for the **target** location: the iSCSI LIFs of the NetApp target SVM, the Pure iSCSI ports, or the iSCSI ports that the Hitachi or HPE Cinder driver uses | vJailbreak does not add discovery addresses. A NetApp SVM is its own iSCSI target, so discovering `svm-a` does not discover `svm-b`. | `esxcli iscsi adapter discovery sendtarget list` |
| **iSCSI sessions are logged in** to the target | Sessions exist before any LUN is mapped, so this is a useful pre-check | `esxcli iscsi session list`; NetApp: `vserver iscsi session show -vserver <target-svm>` |
| Network path: VMkernel ports on the iSCSI network, port binding if you use it, and a consistent MTU end to end | Broken networking gives no paths, or paths that come and go | `vmkping -I <vmk> <target-portal-ip>` (add `-d -s 8972` for jumbo frames) |
| CHAP configured on ESXi, if the array requires it | vJailbreak does not configure CHAP | `esxcli iscsi adapter auth chap get -A <vmhba>` |
| NetApp Selective LUN Map applies to iSCSI too: the target SVM needs iSCSI LIFs on the target FlexVol's owning node or its HA partner | Same as for Fibre Channel | Same commands as for Fibre Channel |

### Protocol rules

- **One LUN, one protocol per host.** VMware does not support one host reaching the same LUN over different protocols ([Broadcom KB 313983](https://knowledge.broadcom.com/external/article/313983/accessing-the-same-storage-through-diffe.html)). Different LUNs over different protocols from one host are fine: for example, the source datastore over FC and the target volume over iSCSI.
- **Hosts with both FC and iSCSI adapters online.** An enabled software iSCSI adapter counts, even on a host that uses only FC for storage.
  - **NetApp ONTAP:** if no igroup on the target SVM already contains the host's initiators, the copy fails with `host has both FC and iSCSI adapters; cannot create a single ONTAP igroup`. Either disable the unused adapter, or create an igroup on the target SVM before migrating, with only the initiators of the protocol the host uses for that SVM:

    ```
    lun igroup create -vserver <target-svm> -igroup <esxi-host>-fc -protocol fcp -ostype vmware -initiator <wwpn1>,<wwpn2>
    ```

    vJailbreak maps the LUN to **every** igroup on the target SVM that contains any of the host's initiators, whatever their protocol. On a host with both adapters online, make sure only igroups of **one** protocol on the target SVM hold the host's initiators, or the LUN is presented over both protocols.
  - **Pure Storage:** register each ESXi host with a single protocol. A host object that holds both IQNs and WWNs presents every connected volume over both protocols, which VMware does not support. If you need both protocols, create **two host objects** for the ESXi host, one with its WWNs and one with its IQN. For hosts with both adapters online, vJailbreak connects the target volume through the host object on the protocol the source datastore uses.
  - **Hitachi Vantara and HPE:** supported, as long as the Cinder backend's protocol is one the host uses to reach that array.
- Whether XCOPY is still offloaded when the source and target LUNs use different protocols is not documented by VMware or the array vendors. The copy completes either way. Use the same protocol for both if you can.

## Storage array configuration

### Pure Storage FlashArray

| Requirement | Why | Failure without it |
|---|---|---|
| A **host object for each ESXi host**, with its IQNs and/or WWPNs. **vJailbreak never creates or edits host objects.** | The target volume is connected only to existing host objects | `no Pure host matches the ESXi HBA identifiers [...]` |
| One single-protocol host object per ESXi host and protocol | See [Protocol rules](#protocol-rules) | Volume presented over two protocols during the copy (unsupported by VMware) |
| An API user that can create, delete, rename and connect volumes | | `failed to create target volume ...`, or errors while connecting the volume |

### NetApp ONTAP

| Requirement | Why | Failure without it |
|---|---|---|
| The **SVM** in the array credentials is the **target SVM**: the SVM that the PCD Cinder backend serves (its `netapp_vserver`) | The target LUN is created, and igroups are searched, in this SVM | The array credentials fail validation (`NetApp ArrayCreds require spec.netAppConfig.svm to be set.`), or the LUN is created in an SVM that ESXi or Cinder cannot use |
| Every disk has a FlexVol, from the array credentials' default FlexVol or chosen per disk in the migration form, and that FlexVol is a pool of the Cinder backend | The LUN is imported into Cinder with the FlexVol as its pool | `failed to import volume ... to Cinder host ...` |
| The target SVM and the source datastore's SVM are on the **same ONTAP cluster** | ONTAP offloads the copy only within one cluster. Copies between SVMs of the same cluster are offloaded ([ONTAP copy offload](https://docs.netapp.com/us-en/ontap/san-admin/storage-virtualization-vmware-copy-offload-concept.html)). | Slow (software) copy |
| An API user with rights on the **target SVM** to: create and delete LUNs, create igroups and add initiators, create and delete LUN maps, and read SVMs, volumes, LUNs and igroups | When no igroup contains the host's initiators, vJailbreak creates one named `vjailbreak-xcopy-<protocol>` | ONTAP permission error during the `CreatingInitiatorGroup` or `MappingVolume` phase |
| Each ESXi host's initiators are already in an igroup on the target SVM, **or** the host has only one protocol online so vJailbreak can create the igroup | See [Protocol rules](#protocol-rules) | `cannot create a single ONTAP igroup` |
| Enough free space in the target FlexVol for the full provisioned size of each disk | | `failed to create target volume ...` |

### Hitachi Vantara VSP

| Requirement | Why | Failure without it |
|---|---|---|
| The Configuration Manager REST API is reachable (see [ports](#network-reachability-from-the-vjailbreak-vm)), and the API user can create and delete LDEVs in the pool | | Validation fails, or the migration fails in the `CreatingVolume` phase |
| The DP pool is one the Cinder backend manages: set **Pool ID** on the array credentials, or let vJailbreak take it from the Cinder backend pool | The LDEV must be in a pool the Cinder backend manages, so Cinder can import it | Import failure, or `failed to apply Cinder backend pool hint` |
| The Hitachi Cinder driver can present LDEVs to the ESXi host: either `hitachi_group_create = True`, or host groups / iSCSI targets already created with the ESXi initiators on the driver's ports | vJailbreak asks the Cinder driver to map the volume | Device not visible after 2 minutes |
| Host groups that contain ESXi initiators use the host mode Hitachi recommends for VMware | Host groups created by the Cinder driver use the driver's setting | Path or ALUA problems |

### HPE 3PAR, Primera, Alletra 9000 and Alletra MP

| Requirement | Why | Failure without it |
|---|---|---|
| A **host object for each ESXi host**, with its WWPNs or IQN, using the **VMware persona**. vJailbreak does not create host objects. | The HPE Cinder driver exports the volume to the existing host object. vJailbreak checks before the copy that a host object owns the ESXi initiators. | `no host object on the array owns the ESXi initiators [...]`. A host with a different persona gives a warning in the migration log. |
| The CPG and the ESXi host object are in the **same virtual domain** (or neither uses domains) | A VLUN cannot be created across domains | `host <name> is in virtual domain ... but CPG <cpg> is in virtual domain ...` |
| The CPG is a pool of the Cinder backend. vJailbreak takes it from the Cinder pool of the mapping. Set **CPG** on the array credentials only if the backend has several CPGs and the mapping names none. | The volume must be created in the volume type's CPG, with its provisioning and compression, or Cinder retypes it slowly on import | `multiple CPGs found (...); set hpeConfig.pool` |
| Provisioning and compression match the Cinder volume type (`hpe3par:provisioning`, `hpe3par:compression`). Primera-class arrays support only thin, or dedup with compression. | vJailbreak creates the volume as Cinder would | Validation errors that name the unsupported combination |
| An API user that can create, delete and read volumes and CPGs, and read hosts | | Validation or `CreatingVolume` failure |

### HPE Nimble and Alletra 5000 / 6000

| Requirement | Why | Failure without it |
|---|---|---|
| The **Pool** on the array credentials is set to the Cinder backend's `nimble_pool_name`. You can leave it empty only when the array has one pool. | Cinder does not report the Nimble pool, so vJailbreak cannot read it from PCD | Validation fails on a multi-pool array: `Cinder does not expose the Nimble pool (cinder.conf nimble_pool_name) and the array has several (pools: ...)` |
| Volume settings match the Cinder volume type and backend: thin or full provisioning (`san_thin_provision`), and the `nimble:dedupe`, `nimble:perfpol-name`, `nimble:folder`, `nimble:iops-limit` and `nimble:encryption` extra specs. Settings Cinder cannot report must be set on the array credentials; the **Credentials** → **Storage Array** page lists them. | The volume is created as Cinder would create it | Validation lists the missing settings, or the import into Cinder fails |
| The HPE Nimble Cinder driver can export volumes to the ESXi host (initiator groups for the ESXi initiators on the driver's data ports) | vJailbreak asks the Cinder driver to map the volume | Device not visible after 2 minutes |

:::note
ESXi reports Nimble volumes as `eui.` devices, not `naa.` devices. Look for `eui.<serial>` when you check for the target device on the ESXi host.
:::

## PCD Cinder configuration

| Requirement | Why | Failure without it | Check |
|---|---|---|---|
| The **volume type** and **Cinder backend name** in the array credentials exactly match PCD | They are validated against PCD | Validation fails: `volume type ... not found in PCD` or `cinder backend ... not found in PCD` | `openstack volume type list`; `openstack volume service list` |
| **The Cinder backend manages the target location.** NetApp: the backend's `netapp_vserver` is the target SVM and the FlexVol is one of its pools. Hitachi and HPE: the pool or CPG is one of the backend's pools. Pure: the backend points at the same array. | The new volume is imported with Cinder "manage existing", and Cinder can only manage what its backend owns | `failed to import volume ... to Cinder host ...` | Backend configuration; `openstack volume backend pool list --detail` |
| The backend's cinder-volume service is **enabled and up** | Cinder rejects manage requests on a disabled or down service | `no active Cinder volume service found for backend ...` | `openstack volume service list` |
| The PCD user can list Cinder services, **or** the Cinder host is set in the array credentials (`host@backend#pool`) | Finding the Cinder host automatically needs the services list, which is often admin-only | `failed to autodiscover Cinder host for backend ...` | Set the Cinder host on the array credentials |
| The volume type is **not encrypted** | XCOPY writes plaintext data. An encrypted volume would not boot. | Validation fails: `volume type ... is encrypted ...` | `openstack volume type show <type>` |
| When the Cinder driver does the mapping (always for Hitachi and HPE): the backend's protocol (FC or iSCSI) is one the ESXi host already uses to reach that array | The driver exports the volume only over its own protocol | Device not visible after 2 minutes | Compare the backend protocol with the [visibility requirements](#esxi-to-target-storage-visibility) |
| **PCD hypervisors** reach the array over the backend's protocol | The migrated VM attaches its volumes on PCD after the copy | The instance fails to boot or attach volumes | Same as any Cinder attach |
| Availability zones: if one VM's disks land on backends in different availability zones, Nova allows it (`cross_az_attach`), or the zones match the target | Each disk is imported into the backend of its own array credentials | Attach or boot failure | Backend availability zone vs. target availability zone |

## Source VMs and datastores

| Requirement | Why | Failure or effect |
|---|---|---|
| The VM's disks are on **VMFS** datastores backed by a mapped array | The copy clones from VMFS to a LUN on the same array | The datastore is not eligible |
| If a datastore has **several extents**, all of them are on the same array | When array credentials discover datastores, a datastore is matched to an array by its first extent only | The datastore is listed only under the array of its first extent; slow (software) copy for the data on the other arrays |
| **Every datastore** of the VM is mapped to array credentials. One VM can span several arrays. | Each disk is copied within its own array | `VM ... uses datastore(s) ... with no ArrayCreds mapping; storage-accelerated copy needs every datastore mapped` |
| Each datastore is mapped to the array credentials of the **array that actually backs it**. Watch for two array credentials that claim the same datastore, for example two SVMs of one NetApp cluster. | A wrong mapping makes the copy cross arrays, which is not offloaded | Slow (software) copy, with no warning |
| Datastore names are unique across the vCenters and datacenters in use | Datastores are mapped by name | The wrong array credentials are used |
| **No snapshots** on the VM. Delete or consolidate them before migrating; vJailbreak does not remove them on this path. | VMware does not offload clones of disks with snapshots ([Broadcom KB 318941](https://knowledge.broadcom.com/external/article/318941/)) | Slow (software) copy |
| A downtime window | Storage Accelerated Copy is cold: vJailbreak powers the VM off before the copy | The VM is down for the duration of the copy |
| RDM disks | They are not copied by Storage Accelerated Copy; the RDM migration flow handles them | — |

## vJailbreak prerequisites

- **Every** array credentials entry in the migration's datastore mapping has validated successfully, even ones no VM uses. One unvalidated entry blocks the whole migration plan.
- The PCD credentials are validated. Until they are, array credentials stay in `PendingPCDValidation`.
- An ESXi SSH key is configured under **Credentials → ESXi SSH**.

## Error to missing requirement

Most errors appear in the migration's log and status, or in the array credentials' validation message. Errors raised before any migration is created appear only in the controller-manager log (`kubectl -n migration-system logs deploy/migration-controller-manager`).

| Error or symptom | Most likely missing requirement | Section |
|---|---|---|
| `failed to connect to storage array <host> (ArrayCreds <name>)`, or array credentials show `Validation failed: ...` | Array API reachability, port, or credentials | [Network](#network-reachability-from-the-vjailbreak-vm) |
| `failed to connect to ESXi via SSH` / `failed to test ESXi connection` | SSH service, root key, lockdown mode, or management IP reachability | [Network](#network-reachability-from-the-vjailbreak-vm), [ESXi](#esxi-host-configuration) |
| `no Pure host matches the ESXi HBA identifiers` | Pure host object missing | [Pure Storage](#pure-storage-flasharray) |
| `host has both FC and iSCSI adapters; cannot create a single ONTAP igroup` | FC and iSCSI both online on the host, and no igroup on the target SVM | [Protocol rules](#protocol-rules), [NetApp](#netapp-ontap) |
| ONTAP permission error while creating the igroup or LUN map | The API user lacks rights on the target SVM | [NetApp](#netapp-ontap) |
| `no host object on the array owns the ESXi initiators` | HPE 3PAR-family host object missing, or ESXi does not reach this array | [HPE 3PAR family](#hpe-3par-primera-alletra-9000-and-alletra-mp), [Visibility](#esxi-to-target-storage-visibility) |
| `... is in virtual domain ... but CPG ... is in virtual domain ...` | HPE host object and CPG in different virtual domains | [HPE 3PAR family](#hpe-3par-primera-alletra-9000-and-alletra-mp) |
| `multiple CPGs found (...); set hpeConfig.pool`, or `Cinder does not expose the Nimble pool ...` | HPE CPG or Nimble pool not determined | [HPE 3PAR family](#hpe-3par-primera-alletra-9000-and-alletra-mp), [HPE Nimble](#hpe-nimble-and-alletra-5000--6000) |
| `failed to create target volume ...` | Free capacity, or permission to create volumes | [Storage array](#storage-array-configuration) |
| `failed to import volume ... to Cinder host ...` | The Cinder backend does not own the target SVM, FlexVol, pool or CPG, or a service problem | [Cinder](#pcd-cinder-configuration) |
| `no active Cinder volume service found for backend ...` | Cinder service down or disabled, or wrong backend name | [Cinder](#pcd-cinder-configuration) |
| **`target device ... not visible on ESXi: device ... not visible after 2m0s`** | **ESXi has no path to the target location**: zoning to the target SVM's LIFs, iSCSI discovery or sessions, NetApp LIF placement (Selective LUN Map), the Cinder driver's ports, or a protocol mismatch with the Cinder backend | [Visibility](#esxi-to-target-storage-visibility), [Hitachi](#hitachi-vantara-vsp), [Cinder](#pcd-cinder-configuration) |
| Copy completes but is very slow; the log shows `/DataMover/HardwareAcceleratedMove is 0` or `reports VAAI Clone Status unsupported` | Hardware acceleration disabled on ESXi, or the device does not support XCOPY | [ESXi](#esxi-host-configuration) |
| Copy is slow, no warning | Datastore mapped to the wrong array, snapshots on the VM, or source and target in different clusters | [Protocol rules](#protocol-rules), [Source VMs](#source-vms-and-datastores) |
| `VM ... uses datastore(s) ... with no ArrayCreds mapping` | A datastore of the VM is not mapped | [Source VMs](#source-vms-and-datastores) |
| The migration plan does not start; the controller-manager log shows `ArrayCreds '<name>' is not validated` | An entry in the mapping has not validated | [vJailbreak prerequisites](#vjailbreak-prerequisites) |

## Pre-migration checklist

Do this once per ESXi cluster and per target location (array, NetApp target SVM and FlexVol, Hitachi pool, or HPE CPG or pool), before the first migration wave.

**Connectivity and access**

- [ ] The vJailbreak VM reaches the array management API on the right port, and the array credentials validate.
- [ ] The vJailbreak VM reaches every ESXi host's management IP on TCP 22, as `root` with the vJailbreak SSH key, and lockdown mode allows it.
- [ ] `/DataMover/HardwareAcceleratedMove` is `1` on every host.

**Storage paths: the visibility test**

- [ ] Every ESXi host reaches the **target** location over the intended protocol:
  - FC: zoned to the FC LIF WWPNs of the target SVM (NetApp) or to the array or driver ports (Pure, Hitachi, HPE); the host's initiators are logged in.
  - iSCSI: the target portals are in Send Targets, and sessions are logged in.
- [ ] NetApp: the target SVM has data LIFs for that protocol on the target FlexVol's node or its HA partner, reachable by the hosts.
- [ ] **Smoke test:** create a small test volume at the target location and present it to one ESXi host the way vJailbreak will:
  - Pure Storage: connect it to the host object.
  - NetApp: map it to the host's igroup on the target SVM.
  - Hitachi and HPE: present it on the ports the Cinder driver uses, or attach a scratch Cinder volume of the backend to the host.

  Then run `esxcli storage core adapter rescan --all` and `esxcli storage core path list -d <device>`. The device must appear, with paths on **one** protocol. Remove the test volume afterwards.

**Array**

- [ ] Pure Storage: one host object per ESXi host and protocol.
- [ ] NetApp: the SVM is the target SVM; FlexVols are Cinder pools; the API user can create LUNs, igroups and LUN maps on the target SVM; for hosts with FC and iSCSI both online, igroups on the target SVM hold the host's initiators for one protocol only.
- [ ] Hitachi Vantara: the driver's ports and group creation are configured, and ESXi is zoned to those ports.
- [ ] HPE 3PAR family: a VMware-persona host object per ESXi host, in the same virtual domain as the CPG.
- [ ] HPE Nimble: the pool is set to the backend's `nimble_pool_name` on multi-pool arrays.
- [ ] Enough free capacity at the target for the full provisioned size of the wave.

**PCD Cinder**

- [ ] The volume type and backend name match, and the volume type is not encrypted.
- [ ] The backend owns the target location: managing a scratch volume into Cinder succeeds.
- [ ] The backend's cinder-volume service is up, and the Cinder host is set on the array credentials if listing services is restricted.
- [ ] PCD hypervisors reach the array over the backend's protocol, and availability zones line up.

**Source VMs**

- [ ] Disks are on VMFS datastores whose extents are all on one array, and every datastore is mapped to the right array credentials.
- [ ] Snapshots are removed or consolidated.
- [ ] A downtime window is planned for the copy.

## References

- [Broadcom KB 313983: accessing the same storage through different transport protocols is not supported](https://knowledge.broadcom.com/external/article/313983/accessing-the-same-storage-through-diffe.html)
- [Broadcom KB 318941: VAAI FAQ, including when Full Copy is not offloaded](https://knowledge.broadcom.com/external/article/318941/)
- [NetApp ONTAP: Selective LUN Map](https://docs.netapp.com/us-en/ontap/san-admin/selective-lun-map-concept.html)
- [NetApp ONTAP: FC and FCoE zoning](https://docs.netapp.com/us-en/ontap/san-config/fibre-channel-fcoe-zoning-concept.html)
- [NetApp ONTAP: VMware copy offload](https://docs.netapp.com/us-en/ontap/san-admin/storage-virtualization-vmware-copy-offload-concept.html)
- [OpenStack Cinder: Hitachi block storage driver](https://docs.openstack.org/cinder/latest/configuration/block-storage/drivers/hitachi-vsp-driver.html)
- [OpenStack Cinder: HPE 3PAR, Primera and Alletra driver](https://docs.openstack.org/cinder/latest/configuration/block-storage/drivers/hpe-3par-driver.html)
- [OpenStack Cinder: HPE Nimble Storage driver](https://docs.openstack.org/cinder/latest/configuration/block-storage/drivers/nimble-volume-driver.html)
