---
title: vJailbreak Accelerated Copy
description: High-performance VM migration using a Proxy VM for direct disk attachment and NBD-based data transfer
---

vJailbreak Accelerated Copy is an advanced data copy method that attaches source VM disks directly to a dedicated Proxy VM and streams the data over NBD (Network Block Device) to the destination. Instead of copying data over the NFC protocol from ESXi, this method leverages vCenter's disk-attach capability to transfer data at near-disk speeds without requiring shared storage arrays.

:::note[Underlying feature]
vJailbreak Accelerated Copy is powered by VMware's **hot-add** disk transport mechanism to attach source disks to the Proxy VM.
:::

:::note[Hot and cold migration both supported]
As of v0.5.0, vJailbreak Accelerated Copy supports both cold and hot for the **Data copy method** option under **Migration Options** — see
[Migration Options](../migration-options/#data-copy-method) for what cold and hot mean. Hot
migration reads changed blocks over the hot-add NBD path via the Proxy VM instead of VDDK.
:::

:::note[VDDK not required]
As of v0.4.10, vJailbreak Accelerated Copy does not require VDDK at any stage. Data is transferred
directly via the hot-add disk transport and NBD streaming. VDDK is never used. This makes it the
recommended copy method when VMware's VDDK download pages are unavailable.
:::

## Overview

### How It Works

Traditional vJailbreak migrations copy VM disk data from VMware ESXi hosts to PCD Cinder volumes over the network using the NFC (Network File Copy) protocol, limited to approximately **1 Gbps per VMDK**.

vJailbreak Accelerated Copy bypasses this limitation by:

1. Powering off the source VM and then taking a snapshot
2. Attaching the frozen snapshot disks directly to a Proxy VM running in vCenter
3. Identifying each disk as a block device inside the Proxy VM using disk UUID matching
4. Exposing each disk as an NBD resource on the Proxy VM via `qemu-nbd`
5. Running `nbdcopy` on the vJailbreak VM to pull data from the Proxy VM directly to the destination Cinder volume

This describes the **cold** data copy path; see the note above for hot migration.

### Benefits

- **Faster migrations**: Direct block-device access avoids NFC protocol overhead
- **No storage array integration required**: Works with VMFS, NFS and vSAN datastores that the Proxy VM's ESXi host can access
- **Lower ESXi host load**: Data is streamed from the Proxy VM, not the ESXi NFC daemon

### Requirements

- **Proxy VM**: A Linux VM running in the same vCenter with `openssh-server` installed. vJailbreak installs `qemu-nbd` automatically on Debian, Ubuntu, Linux Mint and Alpine if the Proxy VM can reach the internet (vJailbreak checks this by running `curl` against `https://8.8.8.8` on the Proxy VM, so `curl` must be installed and outbound HTTPS allowed); otherwise, install it yourself
- **SSH access**: vJailbreak must be able to SSH into the Proxy VM as root
- **Open ports**: The Proxy VM must accept inbound TCP from the vJailbreak VM and agent nodes on **22** (SSH) and the `qemu-nbd` port range, **10809–11808** by default (one port per disk copied in parallel). As of v0.6.0, you can change the range in **Settings** → **Global Settings** → **Advanced** → **Proxy VM Port Range**
- **disk.EnableUUID**: vJailbreak sets it to `TRUE` during onboarding if it is missing, which resets the Proxy VM
- **PVSCSI controller**: At least one SCSI controller on the Proxy VM must be **VMware Paravirtual (PVSCSI)** — vJailbreak auto-adds one during onboarding if a free controller slot is available
- **Datastore accessibility**: The Proxy VM's ESXi host must have access to every datastore that holds the source VM's disks, because vJailbreak attaches those disks to the Proxy VM by their datastore path. VMware's hot-add rules also require the same VMFS version and block size.
- **vCenter permissions**: see [Additional Privileges: vJailbreak Accelerated Copy Migrations](../../introduction/prerequisites/#additional-privileges-vjailbreak-accelerated-copy-migrations). These cover attaching and detaching disks, adding PVSCSI controllers and resetting the Proxy VM; snapshot privileges are in the base set

## Prerequisites

### 1. Proxy VM Requirements

The Proxy VM must have the following utilities installed and running:

| Utility | Purpose |
|---------|---------|
| `openssh-server` | SSH connectivity for vJailbreak to control the Proxy VM |
| `qemu-nbd` | Expose attached block devices as NBD resources |

vJailbreak installs `qemu-nbd` automatically on Debian, Ubuntu, Linux Mint and Alpine when the Proxy VM has internet access.

The Proxy VM must be a **Linux-based OS** (recommended: Ubuntu, Alpine, or Debian) with **root SSH access** enabled.

### 2. vCenter Requirements

- vJailbreak sets **disk.EnableUUID = TRUE** during onboarding if it is missing, and resets the Proxy VM
- The Proxy VM must have (or have room to add) at least one **VMware Paravirtual (PVSCSI)** SCSI controller — see [Configure the SCSI Controller Type](#configure-the-scsi-controller-type-on-the-proxy-vm)
- vCenter must allow disk attach/detach operations on the Proxy VM
- The Proxy VM must be powered on and reachable over SSH
- The Proxy VM's ESXi host must have access to the source VM's datastores (see **Datastore accessibility** under [Requirements](#requirements))


## Setting Up the Proxy VM

### Option A: Deploy from the vJailbreak UI (Easiest)

vJailbreak can deploy and register the Proxy VM in a single step directly from the UI:

1. In the left sidebar, navigate to **Migrations** → **vJailbreak Proxy VMs**
2. Click **Add vJailbreak Proxy VM** and select **Deploy a new vJailbreak Proxy VM**
3. Select your **VMware Credentials** and enter a unique **VM Name**
4. Under **Deployment Target**, select the **Datacenter**, **Datastore** and **Network**, and optionally a **Cluster / Host**
5. Under **VM Network Configuration** (as of v0.6.0), leave **Configure a static IP** off to use DHCP, or turn it on to set a static IP (see **Networks without DHCP** below)
6. Click **Deploy & Register VM**

vJailbreak will import the pre-configured OVA into vCenter, power the VM on, generate and inject an SSH key pair automatically, and register the Proxy VM — no manual key setup required. The VM appears in the list with status **Deploying** and transitions to **Ready** once verification completes (typically 3–5 minutes).

**Networks without DHCP:** In the proxy VM deploy form, turn ON **Configure a static IP** and enter the IP address, subnet mask, and optionally a gateway. Without a gateway, the VM is reachable only from its own subnet. DNS is not configured. Leave the toggle off to use DHCP. The static IP is applied with cloud-init at first boot, so a custom OVA set with `PROXY_VM_OVA_URL` must include cloud-init and open-vm-tools.

:::caution
The OVA image uses default credentials (`root` / `password`) for the initial SSH key injection step. Change the root password on the VM after deployment in production environments.
:::

:::caution[ESXi/vCenter version requirement]
The bundled OVA uses virtual hardware version **vmx-21**, which requires **ESXi 8.0 U2 (vCenter 8.0 U2) or newer**. Deploying it to an older host fails with an "unsupported hardware family" error. On ESXi/vCenter 7.x, use **Option B** to register a manually created Linux VM instead.
:::

### Download the OVA and Deploy Manually

If you prefer to deploy the Proxy VM yourself, download the OVA from the vJailbreak UI and deploy it in vCenter:

1. In the UI, navigate to **Migrations** → **vJailbreak Proxy VMs** and click **Download OVA template** next to **Add vJailbreak Proxy VM**. When **Allow Manual Proxy Onboarding** is enabled in **Global Settings**, the same download is also available as the download icon on the **Register an existing VM** card in the **Add vJailbreak Proxy VM** drawer.
2. In vSphere Client, right-click the target cluster or host and select **Deploy OVF Template**.
3. Select **Local file**, choose the downloaded `ha-proxy-vm.ova`, and complete the wizard (name, compute resource, datastore, network).
4. Power on the VM and note its IP address.
5. Register it using [Option B](#option-b-register-an-existing-linux-vm).

:::note
The OVA has the same requirements as Option A (ESXi/vCenter 8.0 U2 or newer). Once deployed, always register the VM with **Option B**. **Deploy a new vJailbreak Proxy VM** (Option A) is only for deploying a new VM from the UI.
:::

### Option B: Register an Existing Linux VM

:::note
This option appears in the UI only when **Allow Manual Proxy Onboarding** is enabled in **Settings** → **Global Settings** → **Advanced**. It is off by default.
:::

Any Linux VM can serve as the Proxy VM provided it meets the requirements. Install the necessary utilities:

**Ubuntu / Debian:**
```bash
sudo apt update
sudo apt install -y openssh-server qemu-utils
```

**Alpine:**
```bash
apk update
apk add openssh qemu-nbd
```

:::note
Root access is required for SSH and for running `qemu-nbd` commands on the Proxy VM. Ensure `PermitRootLogin yes` is set in `/etc/ssh/sshd_config` if root SSH is not already enabled.
:::

### Configure disk.EnableUUID on the Proxy VM

vJailbreak sets this automatically during onboarding. Set it manually only if you want to avoid the automatic reset of the Proxy VM:

1. In vSphere Client, right-click the Proxy VM and select **Edit Settings**
2. Click **VM Options** → **Advanced** → **Edit Configuration**
3. Find or add the key `disk.EnableUUID` and set the value to `TRUE`
4. Click **OK** and restart the VM if it was already running

### Configure the SCSI Controller Type on the Proxy VM

vJailbreak matches attached disks to block devices inside the Proxy VM using WWIDs, which only a **VMware Paravirtual (PVSCSI)** controller passes through reliably — LSI Logic SAS, LSI Logic Parallel, and BusLogic controllers don't.

During onboarding, vJailbreak inspects the Proxy VM's SCSI controllers and **automatically adds PVSCSI controllers as needed**, on a best-effort basis, up to vSphere's per-VM cap of 4 SCSI controllers. Existing legacy (LSI/BusLogic) controllers are left in place; they simply count against that cap and reduce how many PVSCSI controllers can be added. Onboarding only fails when the Proxy VM has **zero PVSCSI controllers and no free controller slot to add one** (i.e., all 4 slots are already legacy controllers). In that case:

1. Power off the Proxy VM
2. In vSphere Client, right-click the Proxy VM and select **Edit Settings**
3. Under **Virtual Hardware**, remove or change a legacy SCSI controller (**LSI Logic SAS**, **LSI Logic Parallel**, or **BusLogic Parallel**) to **VMware Paravirtual**
4. Click **OK**, power the VM back on, and retry onboarding

:::note
If at least one PVSCSI controller already exists (or vJailbreak was able to add one), onboarding proceeds even with legacy controllers still present. See [Proxy VM Must Use a PVSCSI Controller](../../reference/known-limitations/#proxy-vm-must-use-a-pvscsi-controller).
:::

## SSH Key Configuration

:::note
This section applies to **Option B** (registering an existing VM). When using Option A (UI-based OVA deploy), SSH keys are generated and injected automatically — no manual key steps are needed.
:::

When registering an existing VM, vJailbreak needs SSH access to the Proxy VM. The UI offers two ways to provide the key pair:

### Sub-option 1: Let vJailbreak Generate the Key Pair

1. In the **Add vJailbreak Proxy VM** drawer, select **Register an existing VM**
2. Select your **VMware Credentials** and the **Proxy VM**
3. Under **SSH Access**, choose **Generate Key Pair** and click the **Generate Key Pair** button
4. The UI displays the public key — copy it and add it to `/root/.ssh/authorized_keys` on the Proxy VM:
   ```bash
   # On the Proxy VM (as root)
   echo "<paste public key here>" >> ~/.ssh/authorized_keys
   chmod 600 ~/.ssh/authorized_keys
   ```
5. Click **Register vJailbreak Proxy VM**

vJailbreak stores the generated private key as a Kubernetes secret automatically.

### Sub-option 2: Upload Your Own Private Key

If you have an existing key pair already configured on the VM:

1. Under **SSH Access**, choose **Upload Private Key**
2. Upload the private key file or paste its contents into the text area
3. Confirm the corresponding public key is already in the VM's `authorized_keys`
4. Click **Register vJailbreak Proxy VM**

vJailbreak stores the uploaded private key as a Kubernetes secret and uses it during verification and migration.

#### Generating a Key Pair Manually

If you prefer to generate the key pair yourself outside of vJailbreak:

```bash
ssh-keygen -t rsa -b 4096 -f proxy_vm_key -N ""
```

This produces two files:
- `proxy_vm_key` — private key (upload this into vJailbreak)
- `proxy_vm_key.pub` — public key (add this to the Proxy VM)

On the Proxy VM, append the public key to root's `authorized_keys`:

```bash
# On the Proxy VM (as root)
mkdir -p ~/.ssh
cat >> ~/.ssh/authorized_keys << 'EOF'
<contents of proxy_vm_key.pub>
EOF
chmod 600 ~/.ssh/authorized_keys
```

If you have temporary password SSH access, you can use `ssh-copy-id` from your workstation as a shortcut:

```bash
ssh-copy-id -i proxy_vm_key.pub root@<proxy-vm-ip>
```

:::note
**SSH key requirements:**
- No passphrase — vJailbreak uses the key non-interactively
- Any standard PEM format is accepted: RSA, EC, PKCS#8, or OpenSSH. PuTTY `.ppk` format is not supported
- `PermitRootLogin` must be `yes` or `prohibit-password` in `/etc/ssh/sshd_config` on the Proxy VM
:::

## Registering the Proxy VM in vJailbreak

Once the Proxy VM is set up and the SSH key is ready:

1. In the vJailbreak UI, navigate to **Migrations** → **vJailbreak Proxy VMs** in the left sidebar
2. Click **Add vJailbreak Proxy VM** and choose **Register an existing VM**
3. Fill in the form:
   - **VMware Credentials**: Select the VMware credentials that can see this VM
   - **Proxy VM**: Select the VM from the vCenter inventory. The Proxy VM takes its name from this VM
   - **SSH Access**: Choose **Generate Key Pair** or **Upload Private Key**, as described in [SSH Key Configuration](#ssh-key-configuration)
4. Click **Register vJailbreak Proxy VM**

vJailbreak will verify the Proxy VM by:
- Confirming the VM exists in vCenter
- Retrieving the guest IP via VMware Tools
- Checking `disk.EnableUUID = TRUE` — if not set, vJailbreak will automatically enable it and reset the Proxy VM, so onboarding may take longer than usual
- Establishing an SSH connection
- Verifying `qemu-nbd` is available

The Proxy VM status will update to **Ready** once all checks pass. Any failed checks are reported with a specific error message in the UI.

:::tip
If verification fails, address the reported issue (e.g., install missing utilities, fix SSH access) and click the **Retry verification** icon to re-run the validation without re-entering the form.
:::

## Using vJailbreak Accelerated Copy in a Migration

### Step 1: Create a Migration

1. Navigate to the **Migrations** page and click **Start Migration**
2. Fill in **Source And Destination**, then select the source VMs under **Select VMs**
3. Under **Data Copy, Networks And Storage**, select the **vJailbreak Accelerated Copy** card in **Data Copy Method**

### Step 2: Select Proxy VM

4. A **vJailbreak Proxy VM** section appears below the copy method cards, showing one card per candidate Proxy VM. Click a card to select it
5. One Proxy VM is used for the whole migration. As of v0.6.0, the cards are filtered by datastore access:
   - Only Proxy VMs in **Ready** state whose ESXi host can access the datastores of at least one selected VM are shown
   - A Proxy VM that cannot access the datastores of **every** selected VM is shown greyed out and cannot be selected; its card lists the VMs it cannot reach
   - If exactly one Proxy VM can access the datastores of every selected VM, it is selected automatically
   - If no single Proxy VM can access the datastores of every selected VM, select fewer VMs or migrate them in separate plans

### Step 3: Start the Migration

6. Complete the network and storage mappings under **Data Copy, Networks And Storage**, and review **Migration Options** if needed
7. Click **Start Migration**

:::note
The selected Proxy VM must be in **Ready** state before the migration can proceed. If no Proxy VM is ready, register and verify one first.
:::

## Migration Workflow

When vJailbreak Accelerated Copy is selected with cold migration (**Power off live VMs, then copy**), the migration follows this workflow:

```
┌─────────────────────────────────────────────────────────────────┐
│        vJailbreak Accelerated Copy Flow (cold migration)        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. Validate Prerequisites                                      │
│     ├── Proxy VM is in Ready state                              │
│     ├── SSH connectivity to Proxy VM                            │
│     └── qemu-nbd available on Proxy VM                          │
│                                                                 │
│  2. Provision Destination Resources (standard workflow)         │
│     ├── Create Cinder volumes in PCD                            │
│     └── Attach destination disks to vJailbreak VM               │
│                                                                 │
│  3. Power Off Source VM, then Take Snapshot                     │
│                                                                 │
│  4. Copy the Source Disks:                                      │
│     ├── Attach all frozen snapshot disks to the Proxy VM        │
│     ├── Identify block devices via disk UUID matching           │
│     ├── Expose each disk via qemu-nbd on the first free port    │
│     ├── Copy all disks in parallel with nbdcopy                 │
│     └── Detach and clean up the disks from the Proxy VM         │
│                                                                 │
│  5. Remove Source VM Snapshot                                   │
│                                                                 │
│  6. Disk Conversion (same as normal migration)                  │
│                                                                 │
│  7. Create Target VM in PCD (standard post-copy flow)           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

For hot migration (**Copy live VMs, then power off**, as of v0.5.0), vJailbreak enables Changed Block Tracking (CBT) and takes the snapshot while the source VM keeps running. The first full copy and the later changed-block passes all read the disks through the Proxy VM over NBD, and the source VM is powered off at cutover, before the final pass.

### Component Diagram

The pieces involved and how they interact with each other:

```mermaid
flowchart LR
    ui["vJailbreak UI"]
    subgraph vjb["vJailbreak Appliance"]
        api["API server"]
        ctrl["Controller"]
        pod["Migration Pod"]
    end
    subgraph vmw["VMware Environment"]
        vc["vCenter / ESXi"]
        proxy["Proxy VM"]
    end
    subgraph pcd["Platform9 PCD"]
        cinder[("Cinder Volume")]
    end

    ui -->|Kubernetes API| ctrl
    ui -->|deploy Proxy VM, generate SSH key| api
    api -->|import OVA| vc
    api -->|install SSH key| proxy
    ctrl -->|create and manage| pod
    ctrl -->|Proxy VM config| vc
    ctrl -->|SSH checks| proxy
    vc -->|hot-add disks| proxy
    pod -->|snapshot, attach disks| vc
    pod -->|SSH, NBD| proxy
    pod -->|Proxy VM attach lock| api
    pod -->|write disk data| cinder
```

- **vJailbreak UI → Controller**: manage Proxy VMs and MigrationPlans (Kubernetes API)
- **vJailbreak UI → API server**: deploy a new Proxy VM from the OVA (**Deploy a new vJailbreak Proxy VM**), and generate the SSH key pair when you choose **Generate Key Pair** for an existing VM
- **API server → vCenter/ESXi**: import the OVA, set `disk.EnableUUID` and power on the Proxy VM
- **API server → Proxy VM**: SSH — install the public key of the SSH key pair it generated for the Proxy VM
- **Controller → Migration Pod**: create and manage the Migration Pod (v2v-helper) that performs the copy
- **Controller → vCenter/ESXi**: read the Proxy VM's configuration, IP address and ESXi host, add PVSCSI controllers when needed, and set `disk.EnableUUID` if it is missing (this resets the Proxy VM)
- **Controller → Proxy VM**: SSH — check that `qemu-nbd` is installed. If it is missing, the controller installs it on Debian, Ubuntu, Linux Mint and Alpine Proxy VMs, which needs internet access on the Proxy VM; on other distributions, install it yourself
- **vCenter/ESXi → Proxy VM**: hot-add the frozen source-VM disks
- **Migration Pod → vCenter/ESXi**: take the source-VM snapshot and attach its disks to the Proxy VM
- **Migration Pod → Proxy VM**: SSH — identify block devices and start `qemu-nbd`; the Migration Pod then reads each disk over NBD
- **Migration Pod → API server**: take and release the Proxy VM attach lock, so that migrations sharing a Proxy VM attach their disks one at a time
- **Migration Pod → Cinder Volume**: write the copied disk data to the destination

### Sequence Diagram

The same flow as a sequence diagram, including Proxy VM onboarding (only the operations specific to vJailbreak Accelerated Copy are shown — disk conversion and target VM creation follow the same path as every other copy method):

```mermaid
sequenceDiagram
    autonumber
    actor Admin
    participant API as vJailbreak API server
    participant Ctrl as vJailbreak Controller
    participant vC as vCenter / ESXi
    participant Proxy as Proxy VM
    participant Pod as Migration Pod (v2v-helper)
    participant OS as OpenStack (Cinder/Nova)

    Note over Admin,OS: Onboarding — Option A: Deploy new Proxy VM (OVA)
    Admin->>API: Deploy a new vJailbreak Proxy VM (OVA)
    API->>vC: Import OVA, set disk.EnableUUID, power on VM
    API->>API: Generate SSH keypair, store it as Secret "{proxyVM}-keypair"
    API->>Proxy: Install public key over SSH
    Ctrl->>vC: Check Proxy VM config, PVSCSI controllers, disk.EnableUUID
    Ctrl->>Proxy: Verify SSH and qemu-nbd
    Ctrl-->>Admin: Proxy VM ready

    Note over Admin,OS: Onboarding — Option B: Register an existing VM
    Admin->>Ctrl: Register VM + SSH key (generate or upload)
    Note right of Admin: Generated key: the API server creates Secret "{proxyVM}-keypair",<br/>admin adds the public key to the VM's authorized_keys.<br/>Uploaded key: Secret "{proxyVM}-hot-add-ssh-key"
    Ctrl->>vC: Check Proxy VM config, PVSCSI controllers, disk.EnableUUID
    Ctrl->>Proxy: Verify SSH and qemu-nbd
    Ctrl-->>Admin: Proxy VM ready

    Note over Admin,OS: Migration — vJailbreak Accelerated Copy
    Admin->>Ctrl: Create MigrationPlan (StorageCopyMethod=HotAdd)
    Ctrl->>Pod: Launch v2v-helper (Proxy VM IP + SSH secret)
    Pod->>vC: Cold: power off source VM, then take snapshot
    Note over vC,Pod: Hot: CBT is enabled and the snapshot is taken while the VM runs.<br/>Changed blocks are copied in later passes, and the VM is<br/>powered off at cutover, before the final pass.
    Pod->>vC: Hot-add frozen VMDKs to Proxy VM
    Pod->>Proxy: SSH — match disk WWID to block device
    Pod->>Proxy: SSH — start qemu-nbd per disk
    Proxy-->>Pod: nbdcopy streams disk over NBD
    Pod->>OS: Write stream into Cinder volume
    Pod->>vC: Detach disks, delete snapshot
    Pod-->>Ctrl: Migration succeeded
```

## Limitations

- **Cold and hot copy supported** — see the note near the top of this page for how each works
- **Same vCenter**: Proxy VM and source VM must be managed by the same vCenter instance
- **VMware Tools required**: The Proxy VM must have VMware Tools running so vJailbreak can retrieve its guest IP
- **PVSCSI controller required**: Disk identification only works through a **VMware Paravirtual (PVSCSI)** controller. vJailbreak auto-adds one during onboarding, best-effort, when a free controller slot exists; onboarding fails only if no PVSCSI controller is present and none can be added (all 4 SCSI controller slots are legacy). See [Configure the SCSI Controller Type](#configure-the-scsi-controller-type-on-the-proxy-vm).
- **Disk attaches to a shared Proxy VM run one at a time**: As of v0.5.0, migrations that share a Proxy VM attach their disks one at a time. A migration that finds another one attaching waits for its turn for up to 30 minutes and fails only if its turn does not come within that time. Before v0.5.0, simultaneous attaches could race and fail some migrations. Stagger migration start times or spread migrations across multiple Proxy VMs to avoid long waits.
- **Maximum 60 disks per Proxy VM (including its own boot disk)**: vSphere allows at most **60** virtual disks per VM (4 SCSI controllers × 15 disks). The Proxy VM's own boot disk counts toward this total, so the constraint is **Proxy VM boot disk + attached source disks ≤ 60** — a Proxy VM with a single boot disk can have up to **59** source disks attached at any one time. This is a shared ceiling across **all** migrations using the same Proxy VM concurrently, not a per-migration limit. To migrate more disks in parallel, register additional Proxy VMs and distribute migrations across them.

## Troubleshooting

### Proxy VM Verification Failed

**Symptoms:** Proxy VM stuck in **Pending** or **Verifying** status, or showing **Verification Failed** (or **Deploy Failed** for a VM deployed from the UI) with an error message.

**Resolution by error:**

| Error | Resolution |
|-------|-----------|
| VM not found in vCenter | Verify the VM name exactly matches the vCenter inventory name |
| Guest IP not available | Ensure VMware Tools is installed and running on the Proxy VM |
| `disk.EnableUUID` not set | vJailbreak sets it and resets the Proxy VM automatically. If the error persists, check that the vCenter user has the `Virtual machine.Config.AdvancedConfig` and `Virtual machine.Interaction.Reset` privileges |
| `SSH connection to Proxy VM <ip> failed: ...` | Verify `sshd` is running and port 22 is reachable from the vJailbreak VM and agent nodes |
| `missing components [qemu-nbd] and internet not reachable for auto-install` or `missing components and OS "<os>" is not supported for auto-install` | Give the Proxy VM internet access and click the **Retry verification** icon, or install `qemu-utils` (Debian, Ubuntu, Linux Mint) or `qemu-nbd` (Alpine) yourself |

### qemu-nbd Fails to Start or Serve

```
qemu-nbd failed to start for <disk> on Proxy VM <ip> (ports <start>-<end>): ...
qemu-nbd for <disk> on Proxy VM <ip> port <port> (pid <pid>) started but is not serving
```

**Resolution:**
1. Verify the Proxy VM is still running and SSH is accessible
2. Check that `qemu-nbd` started successfully — review v2v-helper logs
3. Ensure the NBD ports (the **Proxy VM Port Range**, TCP **10809–11808** by default, one per disk copied in parallel) are not blocked by a firewall between the Proxy VM and the vJailbreak VM or agent nodes
4. Confirm the Proxy VM's guest IP is correct (VMware Tools must be running)

### Block Device Not Found in Proxy VM

```
Error: failed to identify block devices on Proxy VM
```

**Resolution:**
1. Verify `disk.EnableUUID = TRUE` is set on the Proxy VM (this is the most common cause)
2. Verify the Proxy VM has a **VMware Paravirtual (PVSCSI)** controller with a free slot — onboarding auto-adds one when possible, but disks can only attach through PVSCSI. See [Configure the SCSI Controller Type](#configure-the-scsi-controller-type-on-the-proxy-vm)
3. Confirm the disk was actually attached — check vCenter → Proxy VM → Edit Settings → Hard Disks
4. SSH into the Proxy VM and run `lsblk` to list visible block devices
5. Check vCenter events for disk attach errors on the Proxy VM

### Disk Attach Fails When Several Migrations Start Together

As of v0.5.0, this race no longer occurs: migrations that share a Proxy VM attach their disks one at a time. A waiting migration logs `Migration <migration-name> is currently attaching disks to Proxy VM <proxy-vm>, waiting for turn...`, checks again every 10 seconds, and fails only if its turn does not come within 30 minutes (`timed out after 30m0s waiting for turn to attach disks to Proxy VM <proxy-vm>`).

**Symptoms (before v0.5.0):** A batch of migrations is started at once and some of them fail early with a vCenter error while attaching disks to the Proxy VM. The remaining migrations proceed into the copy phase normally.

**Cause:** vCenter does not always handle simultaneous VM reconfigure (disk attach) tasks on the same Proxy VM gracefully, so some attach requests are rejected. This is a transient race condition, not a misconfiguration.

**Resolution:**
1. Upgrade to v0.5.0 or later, where disk attaches to a shared Proxy VM are serialized
2. On any version, wait until the other migrations have entered the copy phase, then [retry](../../guides/how-to/retry_failed_migration/) the failed migrations
3. To avoid failures or long waits, stagger migration start times instead of starting a large batch at once, or register additional Proxy VMs and distribute migrations across them

### Snapshot Creation Failed

```
Error: failed to create source VM snapshot
```

**Resolution:**
1. Verify the VMware credentials have snapshot creation permissions
2. A leftover `vjailbreak-hotadd-snap` snapshot from an earlier attempt is removed automatically before a new one is taken. If the logs show `failed to remove pre-existing snapshot 'vjailbreak-hotadd-snap'`, remove that snapshot manually in vCenter and retry
3. Ensure the source VM's datastore has sufficient free space for the snapshot delta files

### Migration Stuck After Snapshot

If the migration is stuck after taking the snapshot and the source VM remains powered off:

1. Check v2v-helper logs for the last successful phase
2. If the Proxy VM became unavailable, the migration will not auto-recover — clean up manually:
   ```bash
   # Remove the snapshot from vCenter
   govc snapshot.remove -vm "<source-vm>" "vjailbreak-hotadd-snap"
   ```
3. Detach any disks vJailbreak attached to the Proxy VM before retrying

## Best Practices

1. **Dedicate the Proxy VM**: Avoid running other workloads on the Proxy VM during migrations to ensure stable performance
2. **Match network placement**: Place the Proxy VM on a network with low latency to the vJailbreak VM for fast NBD transfers
3. **Verify before migrating**: Always confirm the Proxy VM shows **Ready** status before starting a migration
4. **Monitor disk space**: Snapshot delta files consume datastore space — ensure the source VM's datastore has at least 20% free space
5. **Use the recommended OVA**: The pre-built OVA is tested and configured correctly; custom VMs require manual validation of all prerequisites
6. **Rotate SSH keys**: Use a dedicated key pair for vJailbreak and rotate it periodically
