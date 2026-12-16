---
title: Virtual Trusted Platform Module (vTPM) VM Migration
description: Guide for migrating Windows VMs with vTPM and Virtualization Based Security (VBS) enabled
---

## Overview

While Virtualization Based Security (VBS) and Virtual Trusted Platform Module (vTPM) provide important security protections for the VM, V2V helpers and libguestfs require proper read and write access to the VM's disks. Temporarily disabling these features ensures that migration and disk operations can proceed reliably.

The vTPM itself cannot be migrated. It is removed from the source VM before migration, and a new vTPM is attached to the VM in Private Cloud Director (PCD).

:::caution
Windows 11 with vTPM requires an account for login to the VM. Users may need to reset their PIN after disabling vTPM. Ensure you have a **backup email configured** to reset the PIN or recover the password post-migration.
:::

## Impact of Removing the vTPM

:::caution
- **TPM contents are permanently lost**: Removing a vTPM device in vCenter permanently erases all cryptographic keys, secrets, and state data stored inside that virtual TPM.
- **TPM-bound encrypted data becomes inaccessible**: If the guest OS used the vTPM to encrypt drives or files (such as BitLocker, or Linux LUKS bound to the TPM), that data remains on the disk but cannot be decrypted without an external recovery key.
:::

- **Fresh virtual TPM hardware**: When you enable vTPM for the migrated VM, PCD provisions a brand-new, empty swtpm TPM 2.0 device. None of the state from the VMware vTPM is carried over.
- **Re-enabling guest security**: After the VM boots in PCD with the new vTPM attached, you must re-enable and reconfigure any OS-level features that depend on it, such as BitLocker, Windows Hello, Credential Guard, or Linux LUKS key bindings.

## Precautions

Complete these steps **inside the guest OS, in this order, before making any changes in vCenter** (disabling VBS, changing encryption policies, or removing the vTPM):

1. **Back up recovery keys**: Back up BitLocker recovery keys, LUKS headers and passphrases, and any certificates you need, to a location outside the VM.
2. **Decrypt the disks**: Fully decrypt BitLocker and LUKS volumes. Suspending BitLocker is **not** sufficient, because the data remains encrypted on disk and the migration cannot read or convert it.
3. **Disable Credential Guard**, if it is running.

If you skip these steps, the migrated VM may fail to boot, or the migration may fail during conversion. The detailed steps are in [Step 1: Back Up Keys and Decrypt the Guest OS](#step-1-back-up-keys-and-decrypt-the-guest-os).

## Prerequisites

- **VMware Native Key Provider** (default vCenter-level key provider) must be configured for enabling vTPM on the source VM.

![vCenter Key Provider configuration](../../../../../public/images/vtpm-key-provider.png)

- vTPM on PCD is configured at two levels:

  | Level | Key | Value | Purpose |
  |-------|-----|-------|---------|
  | Image (set using a vJailbreak [Profile](../profiles/)) | `hw_tpm_version` | `2.0` | Attaches a vTPM to the migrated VM |
  | Image (set using a vJailbreak [Profile](../profiles/)) | `hw_tpm_model` | `tpm-crb` | Attaches a vTPM to the migrated VM |
  | Flavor | `hw:tpm_secret_security` | `deployment` | Allows the vTPM VM to be live migrated across hosts |

- To live migrate vTPM VMs, the PCD hypervisor hosts must also meet the live migration requirements for vTPM, such as an NFS-backed `/var/lib/libvirt/swtpm` directory and a consistent swtpm user ID across hosts. See [Virtual TPM in the PCD documentation](https://docs.platform9.com/private-cloud-director/virtualized-clusters/virtual-tpm).

## Enabling VBS and vTPM During Windows 11 Installation

When installing Windows 11, the user can enable VBS and vTPM at the OS selection stage by checking **"Enable Windows Virtualization Based Security"**.

![Select guest OS with VBS enabled](../../../../../public/images/vtpm-select-guest-os.png)

On the next stage (Customize hardware), you can verify that the **Trusted Platform Module** is present under **Security Devices**.

![Customize hardware showing TPM present](../../../../../public/images/vtpm-customize-hardware.png)

## Pre-Migration Steps on vCenter

### Step 1: Back Up Keys and Decrypt the Guest OS

Perform these steps while the VM is still running on VMware with its vTPM attached. Run the commands from an elevated Command Prompt or PowerShell session.

#### 1a. Identify encrypted volumes

```powershell
manage-bde -status
```

Check every volume, not only `C:`. Windows 11 may have enabled automatic device encryption without any user action. A volume needs attention if its **Conversion Status** is anything other than **Fully Decrypted**, or its **Protection Status** is **Protection On**.

#### 1b. Back up BitLocker recovery keys

For each encrypted volume, record the recovery password (the 48-digit **Numerical Password**) and store it outside the VM:

```powershell
manage-bde -protectors -get C:
```

Optionally, also back up the recovery password to Active Directory (`Backup-BitLockerKeyProtector`) or Microsoft Entra ID (`BackupToAAD-BitLockerKeyProtector`):

```powershell
$rp = (Get-BitLockerVolume -MountPoint "C:").KeyProtector | Where-Object KeyProtectorType -eq "RecoveryPassword"
Backup-BitLockerKeyProtector -MountPoint "C:" -KeyProtectorId $rp.KeyProtectorId
```

If a volume has no `RecoveryPassword` protector, add one with `manage-bde -protectors -add C: -RecoveryPassword` and record it before continuing.

:::note
Certificates and keys whose private key is held by the TPM (for example, certificates using the Microsoft Platform Crypto Provider, or Windows Hello for Business keys) cannot be exported. They must be re-enrolled after migration.
:::

#### 1c. Decrypt BitLocker volumes

Turn off BitLocker on each encrypted volume. Decrypt **data volumes first**, then the operating system volume. If data volumes are set to auto-unlock, Windows does not allow BitLocker to be turned off on the OS volume until their auto-unlock keys are cleared (`manage-bde -autounlock -clearallkeys C:`).

```powershell
manage-bde -off D:
manage-bde -off C:
```

Decryption runs in the background. Run `manage-bde -status` until every volume reports **Conversion Status: Fully Decrypted** and **Percentage Encrypted: 0.0%**. This can take a long time on large disks. Do not power off the VM before it completes.

:::caution
Suspending BitLocker (`Suspend-BitLocker` or `manage-bde -protectors -disable`) is **not** sufficient. The data stays encrypted on disk, and vJailbreak cannot inspect or convert the guest. Also make sure no Group Policy or Intune policy re-enables BitLocker before the migration completes.
:::

#### 1d. Disable Credential Guard

Starting with Windows 11 22H2 and Windows Server 2025, Credential Guard is enabled by default on eligible systems. To check whether it is running:

```powershell
(Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard).SecurityServicesRunning
```

If the output includes `1`, disable Credential Guard. Turn off the Group Policy or Intune setting that enabled it, or set the `LsaCfgFlags` registry value to `0` under both `HKLM\SYSTEM\CurrentControlSet\Control\Lsa` and `HKLM\SOFTWARE\Policies\Microsoft\Windows\DeviceGuard`. Then restart the VM. If Credential Guard was enabled **with UEFI lock**, follow Microsoft's [Disable Credential Guard](https://learn.microsoft.com/en-us/windows/security/identity-protection/credential-guard/configure#disable-credential-guard) procedure.

#### 1e. Linux guests with LUKS

vJailbreak does not support LUKS-encrypted disks (see [Known Limitations](../../../reference/known-limitations/#luks-encrypted-disks-not-supported)). Before migrating:

1. Back up the LUKS header (`cryptsetup luksHeaderBackup <device> --header-backup-file <file>`) and make sure you know a passphrase for the volume. TPM-bound key slots (for example, those enrolled with `systemd-cryptenroll` or Clevis) do not work after the vTPM is removed.
2. Decrypt the volumes. For LUKS2, you can use `cryptsetup reencrypt --decrypt`.

### Step 2: Power Off the Guest OS

Power off the guest OS on vCenter so that you can edit the VM settings and disable VBS and vTPM.

### Step 3: Disable Virtualization Based Security

1. Right-click the VM in vCenter and select **Edit Settings**.
2. Navigate to the **VM Options** tab.
3. Expand **Virtualization Based Security** and **uncheck** the **Enable** checkbox.
4. Click **OK** to save.

![Disable VBS in VM Options](../../../../../public/images/vtpm-disable-vbs.png)

### Step 4: Change VM Encryption Policies

Change the encryption policies of the VM to the **Datastore Default** policy:

1. Right-click the VM in vCenter.
2. Go to **VM Policies → Edit VM Storage Policies**.
3. Set the VM storage policy to **Datastore Default**.
4. Click **OK** to apply.

![Edit VM Storage Policies menu](../../../../../public/images/vtpm-vm-policies-menu.png)
![Set Datastore Default policy](../../../../../public/images/vtpm-datastore-default-policy.png)

### Step 5: Remove vTPM Device

1. Right-click the VM in vCenter and select **Edit Settings**.
2. Under **Security Devices**, locate the **Virtual TPM** device.
3. Remove the vTPM device and confirm the deletion when prompted.

:::caution
Removing TPM will render all encrypted data on this VM unrecoverable. Before removing it, confirm that you have backed up the recovery keys and that `manage-bde -status` reports every volume as **Fully Decrypted** (see [Step 1](#step-1-back-up-keys-and-decrypt-the-guest-os)).
:::

![Remove vTPM device with data loss warning](../../../../../public/images/vtpm-remove-tpm-device.png)

## Prepare PCD for vTPM

### Step 1: Create a vTPM Profile in vJailbreak

On the **Profiles** page in vJailbreak, create a profile that adds the TPM image metadata to the migrated VM's boot volume. See [Profiles](../profiles/) for details.

- **Profile Name**: for example, `windows-vtpm`
- **OS Family**: `Windows`
- **Image Properties**:

  | Key              | Value     |
  |------------------|-----------|
  | `hw_tpm_version` | `2.0`     |
  | `hw_tpm_model`   | `tpm-crb` |

:::note
Profiles set image metadata, which uses underscore keys (`hw_tpm_version`, `hw_tpm_model`). The colon form (`hw:tpm_version`, `hw:tpm_model`) is only valid as flavor metadata and is ignored if added to a profile.
:::

### Step 2: Create a Flavor with TPM Secret Security

In PCD, create a flavor with the same size as the source VM and add the following metadata:

| Key                      | Value        |
|--------------------------|--------------|
| `hw:tpm_secret_security` | `deployment` |

:::note
- `hw:tpm_secret_security` can only be set on a flavor, not on image metadata or a profile.
- PCD applies this property when the VM is created. Updating the flavor of an existing VM later does not enable vTPM live migration for that VM, which is why the flavor is selected during migration.
- Do not add `hw:tpm_version` or `hw:tpm_model` to this flavor with values that differ from the profile. If the flavor and image values conflict, the VM fails to schedule.
:::

## Start Migration

With VBS disabled, encryption policies reset, and the vTPM device removed, proceed with the migration using vJailbreak as usual, with the following selections:

1. **Flavor**: Assign the flavor created in [Step 2](#step-2-create-a-flavor-with-tpm-secret-security) to the VM. When migrating using the CLI, set `spec.targetFlavorId` on the VM's `VMwareMachine` resource. See [Explicitly select the target OpenStack flavor](../../cli-api/migrating_using_cli_and_kubectl/#optional-explicitly-select-the-target-openstack-flavor).
2. **Profiles**: In **Step 4 (Security Groups, Server Group & Profiles)** of the migration form, select the vTPM profile created in [Step 1](#step-1-create-a-vtpm-profile-in-vjailbreak).

![Migration succeeded in vJailbreak](../../../../../public/images/vtpm-migration-success.png)

## Post-Migration Steps

### Step 1: Verify TPM is Enabled

After the migration completes, verify that a vTPM is attached to the VM in PCD:

- **From the hypervisor**: Run `virsh dumpxml <instance> | grep -i -A3 tpm` to confirm the `<tpm model='tpm-crb'>` block with `<backend type='emulator' version='2.0'>` is present in the VM's XML definition.

![virsh dumpxml showing TPM configuration](../../../../../public/images/vtpm-virsh-tpm-verify.png)

- **From inside the VM**: Open **TPM Management** (`tpm.msc`) and verify that the TPM status shows **"The TPM is ready for use."**

![TPM Management console showing TPM ready](../../../../../public/images/vtpm-tpm-management-console.png)

- **From the key manager**: Run `openstack secret list` and confirm that a secret entry exists for the VM.

If the TPM is missing, run `openstack volume show <boot-volume-id>` and check that `volume_image_metadata` contains `hw_tpm_version` and `hw_tpm_model` with underscore keys.

:::caution
Do not remove the `hw_tpm_version` and `hw_tpm_model` metadata from the boot volume while the VM uses vTPM. Doing so may lead to unexpected failures.
:::

### Step 2: Reset PIN and Re-enable Guest Security Features

Since vTPM was removed before migration, the user will need to reset their PIN using the backup email configured earlier.

Re-enable and reconfigure any OS features that depend on the TPM, such as BitLocker, Windows Hello, Credential Guard, or Linux LUKS key bindings. For example, to re-encrypt the OS volume using the new vTPM and generate a new recovery password:

```powershell
manage-bde -on C: -RecoveryPassword
```

The recovery keys backed up before migration do not apply to the newly encrypted volume. Back up the new recovery password, and re-enroll any TPM-bound certificates or Windows Hello for Business keys.

## Alternative Methods

### Option B: Resize to the TPM Secret Security Flavor After Migration

If the VM was migrated with the vTPM profile but without the TPM secret security flavor, you can resize it after migration:

1. Create the flavor described in [Step 2](#step-2-create-a-flavor-with-tpm-secret-security).
2. Navigate to the migrated VM in PCD and resize it using this flavor.
3. Confirm the resize operation.
4. Verify the TPM as described in [Post-Migration Steps](#step-1-verify-tpm-is-enabled), and confirm that the VM can be live migrated.

:::note
This method has been validated in the field. The PCD documentation describes applying `hw:tpm_secret_security` at VM creation, so selecting the flavor during migration remains the recommended approach.
:::

### Option C: Enable vTPM Using Flavor Metadata Only

If the VM was migrated without the vTPM profile, you can enable vTPM by resizing it to a flavor with TPM metadata.

1. Create a new flavor (or update an existing one) with the same size as the migrated VM, adding the following metadata:

   | Key                      | Value        |
   |--------------------------|--------------|
   | `hw:tpm_model`           | `tpm-crb`    |
   | `hw:tpm_version`         | `2.0`        |
   | `hw:tpm_secret_security` | `deployment` (optional, required for vTPM live migration) |

   ![Edit Flavor with TPM metadata in PCD](../../../../../public/images/vtpm-flavor-metadata.png)

2. Navigate to the migrated VM in PCD, resize it using the newly created flavor, and confirm the resize operation.

   ![Migrated VM details in PCD](../../../../../public/images/vtpm-vm-details-pcd.png)

3. Verify the TPM as described in [Post-Migration Steps](#step-1-verify-tpm-is-enabled).

## Limitations

- PCD supports only TPM version 2.0.
- `hw:tpm_secret_security` can only be set on flavors.
- In PCD releases earlier than 2026.4, Maintenance Mode does not live migrate vTPM VMs. Shut down the VM, cold migrate it, and then start it again.

For more information, see [Virtual TPM in the PCD documentation](https://docs.platform9.com/private-cloud-director/virtualized-clusters/virtual-tpm).
