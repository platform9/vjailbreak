---
title: Storage Accelerated Copy
description: High-performance VM migration using storage array-level XCOPY operations
---

Storage Accelerated Copy is an advanced data copy method that leverages storage array-level XCOPY operations to dramatically improve migration performance. Instead of copying data over the network via the traditional NBD/NFC protocol, this method offloads the data copy to the storage array itself, achieving significantly faster transfer speeds.

:::note[VDDK not required]
Storage Accelerated Copy does not require VDDK at any stage. Disk data is copied directly by the
storage array via `vmkfstools` XCOPY. VDDK is never used. This method is unaffected by VDDK
availability.
:::

## Overview

### How It Works

Traditional vJailbreak migrations copy VM disk data from VMware ESXi hosts to PCD Cinder volumes over the network using the NFC (Network File Copy) protocol. This approach is limited to approximately **1 Gbps per VMDK** due to VMware's NFC protocol constraints.

Storage Accelerated Copy bypasses this limitation by:

1. Creating a target volume directly on the storage array
2. Importing the volume into PCD Cinder
3. Mapping the volume to the ESXi host
4. Using ESXi's `vmkfstools` to perform an XCOPY clone operation directly on the storage array
5. The storage array handles the data copy internally.

### Benefits

- **Dramatically faster migrations**: Array-level copy operations are significantly faster than network-based transfers
- **Reduced network load**: Data doesn't traverse the network between VMware and PCD.
- **Lower ESXi host CPU usage**: The storage array handles the heavy lifting
- **Ideal for large VMs**: Especially beneficial for VMs with large disks (hundreds of GB to TB)

### Requirements

- **Supported storage arrays**: Pure Storage FlashArray, NetApp ONTAP, or Hitachi Vantara VSP
- **Shared storage**: Both VMware datastores and PCD must be backed by the same storage array.
- **ESXi SSH access**: SSH access to ESXi hosts with root privileges
- **Storage connectivity**: ESXi hosts must be connected to the storage array via iSCSI (initiators configured) or Fibre Channel

## Supported Storage Arrays

| Vendor | Product | 
|--------|---------|
| Pure Storage | FlashArray | 
| NetApp   | ONTAP    | 
| Hitachi  | Vantara VSP family |

:::note
Additional storage vendors may be added in future releases. The storage SDK is designed to be extensible.
:::

## Prerequisites

Before using Storage Accelerated Copy, ensure the following prerequisites are met:

### 1. Storage Array Configuration

- Storage array must be accessible from both VMware ESXi hosts and PCD compute nodes
- VMware datastores must be VMFS volumes backed by LUNs on the supported storage array
- PCD Cinder must be configured with a backend driver for the same storage array
- Cinder volume types must be created and mapped to the storage array backend

### 2. ESXi SSH Access

Storage Accelerated Copy requires SSH access to ESXi hosts to execute `vmkfstools` commands. Follow these steps to set up SSH access:

#### Step 1: Enable SSH on ESXi Hosts

**Option A: Using vSphere Client (GUI)**

1. Log in to vSphere Client
2. Navigate to the ESXi host
3. Click on the **Configure** tab
4. Under **System**, select **Services**
5. Find **SSH** in the list of services
6. Right-click on **SSH** and select **Start**
7. (Optional) Right-click again and select **Policy** → **Start and stop with host** to enable SSH automatically on boot

**Option B: Using ESXi Host Client (Direct)**

1. Log in to the ESXi host directly via a web browser: `https://<esxi-host-ip>`
2. Navigate to **Host** → **Actions** → **Services** → **Enable Secure Shell (SSH)**

**Option C: Using ESXi Shell (Console)**

1. Access the ESXi host console (physical or via iLO/iDRAC)
2. Press `F2` to customize system/view logs
3. Log in with root credentials
4. Navigate to **Troubleshooting Options**
5. Select **Enable SSH**
6. Press `Enter` to confirm

#### Step 2: Generate SSH Key Pair

On your workstation or the vJailbreak VM, generate an SSH key pair:

```bash
# Generate RSA key pair (recommended for ESXi compatibility)
ssh-keygen -t rsa -b 4096 -f ~/.ssh/esxi_migration_key -C "vjailbreak-migration"

# When prompted:
# - Enter passphrase: Leave empty (press Enter) for passwordless authentication
# - Confirm passphrase: Press Enter again
```

This will create two files:
- `~/.ssh/esxi_migration_key` - Private key (keep this secure)
- `~/.ssh/esxi_migration_key.pub` - Public key (to be copied to ESXi)

:::caution
**Use RSA keys, not Ed25519**

Ed25519 keys are not reliably accepted for passwordless authentication on ESXi 8.x. Even with the public key correctly installed in `/etc/ssh/keys-root/authorized_keys` (correct permissions, `PubkeyAuthentication` enabled, SSH restarted), the host may keep prompting for a password. Use the 4096-bit RSA key shown above, which works for passwordless SSH across supported ESXi versions.
:::

#### Step 3: Copy Public Key to ESXi Hosts

**Option A: Using ssh-copy-id (Easiest)**

```bash
# Copy public key to ESXi host
ssh-copy-id -i ~/.ssh/esxi_migration_key.pub root@<esxi-host-ip>

# Enter the root password when prompted
```

**Option B: Manual Copy**

If `ssh-copy-id` is not available:

```bash
# Display the public key
cat ~/.ssh/esxi_migration_key.pub

# SSH into the ESXi host
ssh root@<esxi-host-ip>

# On the ESXi host, add the public key to authorized_keys
cat >> /etc/ssh/keys-root/authorized_keys << 'EOF'
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAACAQC... vjailbreak-migration
EOF

# Set correct permissions
chmod 600 /etc/ssh/keys-root/authorized_keys
```

#### Step 4: Test SSH Connection

Verify passwordless SSH access works:

```bash
# Test SSH connection (should not prompt for password)
ssh -i ~/.ssh/esxi_migration_key root@<esxi-host-ip> 

```

If successful, you should be able to log in to ESXi.
#### Step 5: Configure SSH Key in vJailbreak

1. In the left sidebar, navigate to **Credentials** → **ESXi SSH**
2. Click **Configure SSH Key** (or **Edit SSH Key** if a key is already configured). The **Add ESXi SSH Key** (or **Edit ESXi SSH Key**) drawer opens
3. Locate the **SSH Private Key** field
4. Get your private key contents:
   ```bash
   cat ~/.ssh/esxi_migration_key
   ```
5. Copy the entire output (including `-----BEGIN OPENSSH PRIVATE KEY-----` and `-----END OPENSSH PRIVATE KEY-----`)
6. Paste it into the **SSH Private Key** field
7. Click **Save**

:::tip
If no ESXi SSH key is configured, the **Storage Array** page shows a warning banner. Click **Configure Now** in the banner to go to the **ESXi SSH** page.
:::

#### Step 6: Repeat for All ESXi Hosts

Repeat Steps 3-4 for **all ESXi hosts** in your vCenter cluster that host VMs you plan to migrate. The same SSH key pair can be used for all hosts.

```bash
# Example: Copy to multiple hosts
for host in esxi-host1.example.com esxi-host2.example.com esxi-host3.example.com; do
  echo "Configuring $host..."
  ssh-copy-id -i ~/.ssh/esxi_migration_key.pub root@$host
done
```

:::caution
**Security Best Practices:**
- Use a dedicated SSH key pair for vJailbreak migrations (don't reuse existing keys)
- Store the private key securely and restrict access
- Consider disabling SSH on ESXi hosts after migrations are complete
- Use SSH key passphrases in production environments (requires additional configuration)
- Regularly rotate SSH keys
- Monitor SSH access logs on ESXi hosts
:::

:::note
**Troubleshooting SSH Issues:**

If the SSH connection fails:
1. Verify SSH service is running: `ssh root@<esxi-host> "/etc/init.d/ssh status"`
2. Check firewall rules: ESXi firewall must allow SSH (port 22)
3. Verify authorized_keys permissions: Should be `600` or `400`
4. Check ESXi logs: `/var/log/auth.log` for authentication errors
5. Ensure the private key format is correct (OpenSSH format, not PuTTY format)
:::

### 3. Network Connectivity

| Source | Destination | Port | Protocol | Purpose |
|--------|-------------|------|----------|---------|
| vJailbreak | ESXi hosts | 22 | TCP | SSH for vmkfstools commands |
| ESXi hosts | Storage array | 3260 | TCP | iSCSI (if using iSCSI) |
| ESXi hosts | Storage array | Various | FC | Fibre Channel (if using FC) |
| vJailbreak | Storage array | 443 | TCP | Storage array API |

## Configuration

### Understanding Auto-Discovery

When you add PCD credentials to vJailbreak, the system automatically discovers all storage volume backends configured in your PCD environment. For each detected storage backend (NetApp, Pure Storage, Hitachi Vantara, etc.), vJailbreak creates a placeholder ArrayCreds entry with status "Auto-discovered" and credentials marked as "Pending".

#### How Auto-Discovery Works

1. **PCD Configuration**: In PCD, you configure multiple storage volume backends under "Persistent Storage Connectivity" (Cluster Blueprint → Storage). Each volume backend represents a storage array with its driver type (NetApp Data ONTAP, Pure Storage iSCSI, Hitachi, NFS, etc.).

2. **Backend Detection**: When PCD credentials are added to vJailbreak, the system queries the Cinder API to discover all configured volume backends and their properties:
   - Volume Type (e.g., `netapp`, `vt-pure-iscsi`)
   - Backend Name (e.g., `netapp`, `pure-iscsi-1`)
   - Driver Type (e.g., `NetApp Data ONTAP`, `Pure Storage iSCSI`)
   - Cinder Host string

3. **Placeholder Creation**: For each discovered backend, vJailbreak automatically creates an ArrayCreds resource with:
   - **Name**: Derived from the volume type and backend name (e.g., `netapp-netapp`, `vt-pure-iscsi-pure-iscsi-1`)
   - **Vendor**: Automatically identified from the driver type
   - **Source**: Marked as "Auto-discovered"
   - **Credentials**: Status shows "Pending" (requires user input)
   - **PCD Mapping**: Pre-populated with volume type, backend name, and Cinder host

4. **User Completion**: Users then update these auto-discovered entries with the actual storage array credentials (hostname, username, password) to enable Storage Accelerated Copy.

#### Storage Management Page

The Storage Management page displays all auto-discovered storage backends:

| Column | Description |
|--------|-------------|
| **Name** | Auto-generated name based on volume type and backend |
| **Vendor** | Storage array vendor (NetApp Storage, Pure Storage, Hitachi Vantara, N/A) |
| **Volume Type** | Cinder volume type name |
| **Backend Name** | Cinder backend name from configuration |
| **Source** | "Auto-discovered" for automatically detected backends |
| **Credentials** | "Pending" until user provides array credentials |
| **Actions** | Edit (to add credentials) and Delete |

![Storage Management Page](../../../assets/storagemanagementpage.png)

#### Example: PCD with Multiple Storage Backends

In PCD, storage backends are configured in the **Cluster Blueprint** under **Persistent Storage Connectivity**. Each volume backend can have multiple configurations, and each configuration represents a connection to a storage array.

![PCD Cluster Blueprint - Storage Configuration](../../../assets/clusterblueprint.png)

In the example above, PCD has three volume backends configured:
1. **nfs** - NFS backend with driver "NFS"
2. **netapp** - NetApp backend with driver "NetApp Data ONTAP"
3. **vt-pure-iscsi** - Pure Storage backend with driver "Pure Storage iSCSI"

Each backend can have multiple configurations (shown as "Volume Backend Configurations" with the + button). For example:
- The `nfs` volume backend might have one configuration named `nfs-backend`
- The `netapp` volume backend might have one configuration named `netapp`
- The `vt-pure-iscsi` volume backend might have multiple configurations: `pure-iscsi-1`, `pure-iscsi-2`, etc.

**Important**: For each volume type, you can configure multiple storage arrays. This is useful when you have multiple Pure Storage or NetApp arrays in your environment, each serving different datastores.

```
Storage Volume Backend Configuration (Example):
├── nfs (Volume Type)
│   └── nfs-backend (Backend Configuration)
│       ├── Driver: NFS
│       └── Backend Name: nfs-backend
├── netapp (Volume Type)
│   └── netapp (Backend Configuration)
│       ├── Driver: NetApp Data ONTAP
│       └── Backend Name: netapp
└── vt-pure-iscsi (Volume Type)
    ├── pure-iscsi-1 (Backend Configuration #1)
    │   ├── Driver: Pure Storage iSCSI
    │   └── Backend Name: pure-iscsi-1
    └── pure-iscsi-2 (Backend Configuration #2)
        ├── Driver: Pure Storage iSCSI
        └── Backend Name: pure-iscsi-2
```

After adding PCD credentials to vJailbreak, the system automatically creates ArrayCreds placeholders for each backend configuration:
- `nfs-nfs-backend` (Vendor: N/A, Credentials: Pending) - *Cannot be used for Storage Accelerated Copy*
- `netapp-netapp` (Vendor: NetApp Storage, Credentials: Pending)
- `vt-pure-iscsi-pure-iscsi-1` (Vendor: Pure Storage, Credentials: Pending)
- `vt-pure-iscsi-pure-iscsi-2` (Vendor: Pure Storage, Credentials: Pending)

:::tip
Only storage backends with supported vendors (Pure Storage, NetApp, and Hitachi Vantara) can be configured for array-level XCOPY operations. NFS and other backends are still auto-discovered, but cannot be used for Storage Accelerated Copy. Support for additional storage vendors will be added in future releases.
:::

## NetApp ONTAP

NetApp ONTAP arrays are supported for Storage Accelerated Copy. A Cinder backend that uses the NetApp Data ONTAP driver is auto-discovered and shown as **NetApp Storage** on the Storage Management page.

On NetApp, every migrated disk becomes a LUN, and each LUN is created in a **FlexVol** inside the backend's **SVM** (Storage Virtual Machine). You can set a default FlexVol for the whole array on its ArrayCreds, and change it for any disk when you create a migration. Every NetApp disk must have a FlexVol, either the default or one chosen for that disk, before the migration can start.

### How FlexVol placement works

1. **vJailbreak discovers the FlexVols.** When you save the NetApp array credentials, vJailbreak connects to the ONTAP management interface and lists the FlexVols in the SVM you entered. These FlexVols are the choices offered both in the array credentials and in the migration form.
2. **You set a default on the ArrayCreds (optional).** The **Default FlexVol** you choose applies to every disk on that array unless you change it for a disk.
3. **You can change the FlexVol for each disk when you migrate.** The migration form lists every disk on a NetApp-backed datastore with its default already selected. Choose a different FlexVol for any disk that should go elsewhere.
4. **Every disk needs a FlexVol.** If the ArrayCreds has no default and you don't choose a FlexVol for a disk, the migration cannot be submitted.

For each disk, the FlexVol is chosen in this order:

| Order | Source | Where it is set |
|-------|--------|-----------------|
| 1 | FlexVol chosen for the disk | Migration form, **Disk placement (NetApp)** table |
| 2 | Default FlexVol of the ArrayCreds | Storage Management, NetApp array credentials |
| 3 | None: the migration is blocked | |

vJailbreak never picks a FlexVol on its own.

:::caution[Choose FlexVols that Cinder can use]
The FlexVols offered are every FlexVol in the SVM on the array. vJailbreak does not check them against your PCD Cinder configuration. After the LUN is created, it is imported into Cinder with the FlexVol as its Cinder pool (`<cinder-host>#<flexvol>`). The FlexVol you choose must therefore be a pool that the PCD NetApp Cinder backend serves and that matches the volume type. Check the backend's `netapp_pool_name_search_pattern` and the volume type's extra specs.

If the FlexVol is not a valid pool, Cinder rejects the import before any data is copied, the migration fails, and vJailbreak deletes the LUN it created. See [Cinder Manage Volume Failed](#cinder-manage-volume-failed).
:::

### NetApp-specific fields

When you edit a NetApp entry on the Storage Management page, a **NetApp Target** section is shown:

| Field | Required | Description |
|-------|----------|-------------|
| **SVM** | Yes | The SVM where migration LUNs are created. It must exist on the array. |
| **Default FlexVol** | No | A FlexVol in that SVM, used for every disk on this array unless you change it for a disk in the migration form. Leave it empty to choose a FlexVol for each disk. If you set it, it must exist in the SVM, or validation fails. |

:::tip
Set a **Default FlexVol** when most disks on the array go to the same FlexVol. You then only need to change the exceptions in the migration form. A default is required for [Cluster Conversion](#cluster-conversion).
:::

### Choosing a FlexVol per disk

When **Storage Accelerated Copy** is selected and at least one datastore is mapped to NetApp array credentials, a **Disk placement (NetApp)** table appears in the migration form, under the datastore-to-array mapping. It has one row for each disk of each selected VM that is on a NetApp-backed datastore:

| Column | Description |
|--------|-------------|
| **VM** | The VM the disk belongs to |
| **Disk** | The vSphere disk label, for example `Hard disk 2` |
| **Size** | Disk size |
| **Datastore** | The source VMware datastore |
| **Array** | The NetApp array credentials the datastore is mapped to |
| **FlexVol** | The FlexVol to create the disk in |

The **FlexVol** list holds the FlexVols discovered in the array's SVM:

- If the array credentials have a default, the first entry reads **Default: `<flexvol>` (from ArrayCreds)**. Leave it selected to use the default.
- If there is no default, the first entry reads **— choose —**, and you must pick a FlexVol for that disk.
- To use a different FlexVol for one disk, pick it from the list. Other disks are not affected.

![Disk placement (NetApp) table in the migration form, with a disk that still needs a FlexVol](../../../assets/netapp-disk-placement.png)

**The migration cannot be submitted until every NetApp disk has a FlexVol.** If any disk has neither a FlexVol chosen for it nor a default on its array credentials, the table shows the following error, and the **Start Migration** button (**Retry** when retrying) stays disabled:

```
Choose a FlexVol for <N> disk(s): their ArrayCreds has no default FlexVol
```

Choose a FlexVol for each highlighted row, or set a **Default FlexVol** on the array credentials.

Choices are cleared automatically when they no longer apply: when you deselect the VM, remap the datastore to other array credentials, change the copy method, or when the FlexVol is no longer in the array's SVM.

:::note
FlexVol choices belong to a specific VM, so they are not saved in [Migration Templates](../../guides/how-to/migration_templates/). They apply only to NetApp disks. Disks on Pure Storage, Hitachi Vantara or other arrays are not affected.
:::

### Viewing where each disk was placed

On the migration's detail page, the **Disks** section of the **Details** tab has a **FlexVol** column for NetApp disks:

![FlexVol column in the Disks section of the migration Details tab](../../../assets/netapp-details-flexvol.png)

| Value | Meaning |
|-------|---------|
| `<flexvol> (chosen)` | The FlexVol was chosen for this disk in the migration form |
| `<flexvol> (ArrayCreds default)` | The disk uses the default FlexVol of its array credentials |
| `Not set` | Neither is set. The migration fails for this disk (see [NetApp: disk has no FlexVol](#netapp-disk-has-no-flexvol)) |

### Retrying a migration

When you [retry a failed migration](../../guides/how-to/retry_failed_migration/), the retry form shows the FlexVol choices of the VM being retried. You can keep them, change them, or reset a disk to the default before you retry.

### Cluster Conversion

Cluster Conversion does not show the **Disk placement (NetApp)** table, so every disk uses the default FlexVol of its array credentials. Each NetApp array credentials mapped in a Cluster Conversion must have a **Default FlexVol**. Otherwise the conversion cannot be submitted, and the form shows:

```
Cluster Conversion cannot pick a FlexVol per disk. Set a default FlexVol on NetApp array credentials: <names>.
```

### Using the CLI or API

The SVM and default FlexVol are set in `spec.netAppConfig` of the `ArrayCreds` resource. Only `svm` is required:

```yaml
apiVersion: vjailbreak.k8s.pf9.io/v1alpha1
kind: ArrayCreds
metadata:
  name: netapp-netapp
  namespace: migration-system
spec:
  vendorType: netapp
  netAppConfig:
    svm: cinder_svm
    flexVol: cinder_vol1   # optional default FlexVol
  # secretRef, openstackMapping, ...
```

To choose the FlexVol for each disk, set `spec.diskPlacementOverridesPerVM` on the `MigrationPlan`. It maps each VM name, as listed in `spec.virtualMachines`, to a map from the vSphere disk label to the FlexVol:

```yaml
apiVersion: vjailbreak.k8s.pf9.io/v1alpha1
kind: MigrationPlan
metadata:
  name: vm-migration-app1
  namespace: migration-system
spec:
  migrationTemplate: migrationtemplate-app1
  diskPlacementOverridesPerVM:
    app-server-01:
      "Hard disk 1": cinder_vol1
      "Hard disk 3": cinder_vol_2
  virtualMachines:
    - - app-server-01
```

- List only the disks that need a FlexVol other than the default. Disks without an entry use the ArrayCreds default.
- Entries for disks that are not on NetApp-backed datastores are ignored.
- vJailbreak does not check the FlexVol names in this field against the SVM. A name that does not exist in the SVM, or that is not a valid Cinder pool, makes the migration fail for that disk. Use names from the ArrayCreds `status.backendTargets` list for the SVM.

### NetApp prerequisites

- The NetApp backend is configured in PCD Cinder, and its volume service is running
- The FlexVols you use are pools of that Cinder backend
- The ESXi hosts have SAN connectivity (iSCSI or Fibre Channel) to the SVM
- vJailbreak can reach the ONTAP management interface on port 443

## Hitachi Vantara

Hitachi Vantara VSP arrays are supported for Storage Accelerated Copy, and the workflow is the same as for the other vendors. A Cinder backend backed by a Hitachi driver is auto-discovered and shown as **Hitachi Vantara** on the Storage Management page.

### Hitachi-specific fields

When you edit a Hitachi Vantara entry, an extra **Hitachi Vantara Target** section is shown. Both fields are optional:

| Field | Description |
|-------|-------------|
| **Pool ID** | Decimal DP pool ID where target volumes are created. Leave empty to auto-select when the array has exactly one DP pool. |
| **REST Port** | Configuration Manager REST API port. Defaults to `443`. |

### Hitachi prerequisites

- The Hitachi backend is configured in PCD Cinder and its volume service is running
- The ESXi hosts have SAN connectivity (iSCSI or Fibre Channel) to the array
- vJailbreak can reach the array's management endpoint

## Using the UI

Storage Accelerated Copy can be configured entirely through the vJailbreak UI with automatic backend discovery:

### Step 1: Add PCD Credentials

If not already done:
1. Navigate to **Credentials** → **PCD/OpenStack**
2. Add your PCD credentials
3. vJailbreak will automatically discover all storage volume backends configured in PCD

### Step 2: Configure Storage Array Credentials

1. Navigate to **Storage Management**
2. You'll see auto-discovered entries for each PCD storage backend:
   - **Name**: Auto-generated (e.g., `netapp-netapp`, `vt-pure-iscsi-pure-iscsi-1`)
   - **Vendor**: Auto-identified from driver type
   - **Volume Type**: Pre-populated from PCD configuration
   - **Backend Name**: Pre-populated from PCD configuration
   - **Source**: "Auto-discovered"
   - **Credentials**: "Pending" (requires your input)

3. Click the **Edit** icon for a storage array entry

![Storage Array Credentials Edit](../../../assets/credsedit.png)

4. Fill in the storage array credentials:
   - **Hostname/IP**: Storage array management IP address
   - **Username**: Array administrator username
   - **Password**: Array administrator password
   - **Skip SSL Verification**: Enable for testing environments (disable in production)
   - **NetApp only**: the **SVM** (required) and an optional **Default FlexVol**. If you leave the default empty, you choose a FlexVol for each disk in the migration form. See [NetApp ONTAP](#netapp-ontap)
   - **Hitachi Vantara only**: optional Pool ID and REST Port (see [Hitachi Vantara](#hitachi-vantara))
5. Click **Save**
6. The system will:
   - Validate the credentials
   - Connect to the storage array
   - Auto-discover VMware datastores backed by this array
   - Update the status to show validation results

### Step 3: Configure ESXi SSH Key

1. In the left sidebar, navigate to **Credentials** → **ESXi SSH**
2. Click **Configure SSH Key** if no key is configured yet (or **Edit SSH Key** to replace it)
3. Paste your ESXi SSH private key into the **SSH Private Key** field (see the [ESXi SSH Access](#2-esxi-ssh-access) section for key generation steps)
4. Click **Save**

### Step 4: Create Migration with Storage Accelerated Copy

1. When creating a migration plan, select **Storage Accelerated Copy** as the storage copy method

![Storage Accelerated Copy](../../../assets/trigger-mig.png)

2. The UI will automatically map datastores to ArrayCreds if everything is configured correctly
3. **NetApp only**: review the **Disk placement (NetApp)** table under the datastore mapping. Each disk shows the default FlexVol of its array. Choose a different FlexVol for any disk that should go elsewhere, and choose one for every disk that has no default. The migration cannot start until every NetApp disk has a FlexVol (see [Choosing a FlexVol per disk](#choosing-a-flexvol-per-disk))
4. Start the migration - it will use array-level XCOPY for data transfer

:::note
**Auto-Discovery Benefits:**
- No manual typing of volume types, backend names, or Cinder host strings
- Automatic vendor identification from driver type
- Pre-populated PCD mapping configuration
- Automatic datastore-to-array mapping
- Reduced configuration errors
:::

## Migration Workflow

When Storage Accelerated Copy is enabled, the migration follows this workflow:

```
┌─────────────────────────────────────────────────────────────────┐
│                    Storage Accelerated Copy Flow                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. Validate Prerequisites                                      │
│     ├── Storage provider credentials                            │
│     ├── ESXi SSH key                                            │
│     └── Array connectivity                                      │
│                                                                 │
│  2. Connect to ESXi Host via SSH                                │
│                                                                 │
│  3. Power Off Source VM (required for XCOPY)                    │
│                                                                 │
│  4. For Each Disk:                                              │
│     ├── Create target volume on storage array                   │
│     │   (NetApp: LUN in the disk's FlexVol)                     │
│     ├── Import volume to Cinder (manage existing)               │
│     ├── Create/update initiator group with ESXi IQN             │
│     ├── Map volume to ESXi host                                 │
│     ├── Rescan ESXi storage adapters                            │
│     ├── Wait for target device to appear                        │
│     ├── Execute vmkfstools XCOPY clone                          │
│     └── Monitor clone progress                                  │
│                                                                 │
│  5. Convert Volumes (same as normal migration)                  │
│                                                                 │
│  6. Create Target VM in PCD                               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Migration Phases

When using Storage Accelerated Copy, you'll see these additional migration phases:

| Phase | Description |
|-------|-------------|
| `ConnectingToESXi` | Establishing SSH connection to ESXi host |
| `CreatingInitiatorGroup` | Creating/updating initiator group on storage array |
| `CreatingVolume` | Creating target volume on storage array |
| `ImportingToCinder` | Importing volume to PCD Cinder |
| `MappingVolume` | Mapping volume to ESXi host |
| `RescanningStorage` | Rescanning ESXi storage adapters |
| `StorageAcceleratedCopyInProgress` | XCOPY clone operation in progress |

## Limitations

- **Cold migration only**: VMs must be powered off during the copy operation (no live migration support)
- **Shared storage required**: Source and destination must be on the same storage array
- **VMFS datastores only**: NFS datastores are not supported
- **No CBT support**: Changed Block Tracking is not used; a full disk copy is performed
- **Single array per datastore**: Each datastore can only be mapped to one ArrayCreds
- **NetApp: one FlexVol per disk**: A disk's LUN is created in a single FlexVol. Cluster Conversion uses only the default FlexVol of the array credentials

## Troubleshooting

### Common Issues

#### ESXi SSH Connection Failed

```
Error: failed to connect to ESXi via SSH
```

**Resolution**:
- Verify SSH is enabled on the ESXi host
- Check that the SSH private key is correctly stored in the `esxi-ssh-key` secret
- Ensure network connectivity between vJailbreak and ESXi host on port 22

#### Storage Array Connection Failed

**Symptoms:**
```
Error: failed to connect to storage array: authentication failed
```

**Solutions:**
1. Verify credentials in the Storage Management UI:
   - Navigate to **Storage Management**
   - Check the array credentials are correct
   - Re-enter credentials if needed

2. Test connectivity from vJailbreak to storage array:
   - Ensure network connectivity on port 443 (HTTPS)
   - Check firewall rules between vJailbreak and storage array
   - Verify API access is enabled on the array

3. Check array-specific requirements:
   - **Pure Storage**: Ensure API token or username/password has sufficient permissions
   - **NetApp**: Verify ONTAP management interface is accessible
   - **Hitachi Vantara**: Verify the array management endpoint is reachable on the configured REST port (default 443)

#### ESXi Device Not Found

**Symptoms:**
```
Error: timeout waiting for device naa.624a9370... to appear on ESXi host
```

**Solutions:**
1. Verify iSCSI initiator is configured on ESXi:
   - Log in to ESXi via SSH
   - Run: `esxcli iscsi adapter list`
   - Ensure iSCSI software adapter is enabled

2. Check network connectivity from ESXi to storage array:
   - Verify ESXi can reach storage array management IP
   - Check iSCSI network configuration
   - Verify VLAN/network segmentation allows iSCSI traffic

3. Manually rescan storage:
   ```bash
   esxcli storage core adapter rescan --all
   esxcli storage core device list | grep naa.624a9370
   ```

4. Verify LUN masking/mapping on the storage array:
   - Check initiator group includes ESXi IQN
   - Verify volume is mapped to the correct initiator group
   - Check for iSCSI authentication issues (CHAP)

#### Cinder Manage Volume Failed

**Symptoms:**
```
Error: failed to manage existing volume: volume not found on backend
```

**Solutions:**
1. Verify volume exists on the storage array:
   - Check storage array management interface
   - Confirm volume was created successfully

2. Check Cinder backend configuration:
   - Verify Cinder services are running in PCD
   - Ensure volume backend name matches ArrayCreds configuration
   - Check that the Cinder host string is correct

3. Ensure volume naming matches backend expectations:
   - **Pure Storage**: Volume name must match exactly
   - **NetApp**: Full LUN path must be provided

   **NetApp**: the LUN is imported with the disk's FlexVol as its Cinder pool (`<cinder-host>#<flexvol>`). If that FlexVol is not a pool of the Cinder backend, or does not match the volume type, Cinder rejects the import. Check the FlexVol shown for the disk on the migration's **Details** tab, then choose a FlexVol that the backend serves (see the backend's `netapp_pool_name_search_pattern`) and [retry the migration](../../guides/how-to/retry_failed_migration/).

4. Review Cinder logs for detailed errors:
   - Check PCD Cinder volume service logs
   - Look for backend connection issues
   - Verify the `cinderHost` field in ArrayCreds matches a running Cinder service

#### NetApp: Disk Has No FlexVol

**Symptoms:**
```
disk "Hard disk 2" has no NetApp FlexVol: choose one for it in the migration form or set a default FlexVol on ArrayCreds "netapp-netapp"
```

**Cause:** The disk is on a NetApp-backed datastore, no FlexVol was chosen for it, and its array credentials have no **Default FlexVol**. The migration form blocks this case, so it usually happens with a `MigrationPlan` created through the CLI or API, or when the default was removed after the plan was created.

**Resolution:** Do one of the following, then [retry the migration](../../guides/how-to/retry_failed_migration/):
- In the retry form, choose a FlexVol for the disk in the **Disk placement (NetApp)** table.
- Set a **Default FlexVol** on the array credentials in **Storage Management**.
- Add the disk to `spec.diskPlacementOverridesPerVM` of the `MigrationPlan` (see [Using the CLI or API](#using-the-cli-or-api)).

#### NetApp Array Credentials Validation Failed

**Symptoms:** The NetApp entry on the **Storage Management** page shows a failed validation, with one of these messages:
```
NetApp ArrayCreds require spec.netAppConfig.svm to be set.
SVM "<svm>" not found on the NetApp array
FlexVol "<flexvol>" not found on SVM "<svm>"
```

**Resolution:**
- Enter the **SVM** name. It is required.
- Make sure the SVM exists on the array and that the array user can see it.
- If you set a **Default FlexVol**, make sure it exists in that SVM. Otherwise clear the field and choose a FlexVol for each disk in the migration form.

#### vmkfstools Clone Failed

**Symptoms:**
```
Error: vmkfstools clone failed: Unable to create raw disk
```

**Solutions:**
1. Check ESXi SSH connectivity and authentication:
   - Verify SSH key is configured correctly in vJailbreak
   - Test SSH connection manually
   - Check ESXi SSH service is running

2. Verify vmkfstools is available:
   ```bash
   vmkfstools --version
   ```

3. Check source VMDK accessibility:
   ```bash
   ls -lh /vmfs/volumes/<datastore>/<vm-name>/<disk>.vmdk
   ```

4. Verify target device is visible:
   ```bash
   ls -lh /vmfs/devices/disks/naa.*
   ```

5. Check ESXi host logs:
   ```bash
   tail -f /var/log/vmkernel.log
   ```

6. Ensure sufficient free space on ESXi:
   - RDM descriptor files require space on the datastore
   - Check datastore free space

#### Clone Progress Stalled

**Symptoms:**
```
Error: clone progress stalled - no update for 5 minutes
```

**Solutions:**
1. Check storage array performance and load:
   - Review array management interface for performance metrics
   - Check for high I/O load or resource contention
   - Verify no array-level issues or alerts

2. Verify ESXi storage adapter health:
   ```bash
   esxcli storage core adapter list
   ```

3. Review vmkfstools process on ESXi:
   ```bash
   ps | grep vmkfstools
   ps -c | grep vmkfstools
   ```
   - Check if process is still running
   - Look for any error indicators

4. Check for network issues:
   - Verify stable connectivity between ESXi and storage array
   - Check for packet loss or latency issues

5. Consider increasing timeout settings:
   - For very large disks, the operation may take longer than expected
   - Monitor array performance to ensure copy is progressing

#### Retry Fails: Volume Name Already in Use on the Array

**Symptoms:**
```
failed to create target volume vjb-<vm-name>-<disk-name>: failed to create volume vjb-<vm-name>-<disk-name>: Response code: 400, ResponeBody: [{"msg": "Name belongs to a volume that has been destroyed and is pending eradication.", ...}]
```

**Cause:**

When a Storage Accelerated Copy migration fails, vJailbreak deletes the target volume it created on the array (named `vjb-<vm-name>-<disk-name>`). Many arrays do not remove a deleted volume immediately. They keep it in a trash or recovery queue for a retention period and continue to reserve its name. A retry creates a volume with the same name, so it fails until the deleted volume is purged. How long the volume is retained, and how to purge it, depend on the array.

**Resolution:**

1. Note the volume name from the error message (`vjb-<vm-name>-<disk-name>`).
2. On the storage array, remove the leftover volume as described below.
3. [Retry the migration](../../guides/how-to/retry_failed_migration/).

| Array | What happens on delete | What to do before retrying |
|-------|------------------------|----------------------------|
| **Pure Storage FlashArray** | The volume is destroyed and moved to **Destroyed Volumes**. It stays there, with its name reserved, until the array's eradication delay expires (24 hours by default). | Eradicate the volume: in the Purity UI go to **Storage → Volumes → Destroyed Volumes** and eradicate it, or run `purevol eradicate <volume-name>`. Alternatively, wait for the eradication delay to expire. |
| **NetApp ONTAP** | vJailbreak deletes the LUN. If the containing volume was also deleted, ONTAP keeps it in the volume recovery queue for its retention period. | Check for a leftover LUN with the same name and delete it. If a deleted volume is in the recovery queue, run `volume recovery-queue show`, then `volume recovery-queue purge -vserver <svm> -volume <volume-name>`. |
| **Hitachi Vantara VSP** | The LDEV is deleted directly, with no recycle bin. A leftover LDEV is usually from an interrupted cleanup. | Look for an LDEV whose label starts with `vjb-<vm-name>-<disk-name>`. Remove its host group path (LUN mapping), then delete the LDEV. |

:::caution
Only remove volumes that belong to the failed migration, which you can identify by the `vjb-` prefix and the VM and disk name in the error. Do not remove a volume that is attached to a running VM. Retention periods and purge permissions depend on your array configuration, so check your array's documentation if the steps above do not apply.
:::

### Checking ArrayCreds Status

You can check the status of your storage array credentials in the UI:

1. Navigate to **Storage Management**
2. Check the **Credentials** column - it should show "Valid" after successful configuration
3. The system will display discovered datastores for each array
4. Any validation errors will be shown in the status column

## Best Practices

1. **Validate prerequisites first**: Ensure all connectivity and credentials are working before starting migrations
2. **Schedule during maintenance windows**: VMs must be powered off during copy
3. **Monitor array performance**: Large migrations can impact array performance
4. **Use for large VMs**: The setup overhead makes this most beneficial for VMs with large disks
5. **Batch similar VMs**: Group VMs on the same datastore for efficient migrations
