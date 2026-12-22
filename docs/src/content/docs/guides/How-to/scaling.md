---
title: Scale vJailbreak
description: You can scale up vJailbreak to perform more parallel migrations
---

vJailbreak can be scaled to perform multiple migrations in parallel by deploying additional `agents`, enabling greater efficiency and workload distribution.

Additional agents can be created in the Agents tab of the vJailbreak dashboard using the "Scale Up" button. You will need to choose the destination OpenStack credentials, the size of the agent VM(s), and the number of agent nodes up to a maximum of 5 per scale-up. Additional agent nodes can be scaled up in batches of 5, providing the flexibility to change agent VM sizes to help with throttling network traffic.

:::caution
It is entirely possible to fully saturate a 10Gb network with many parallel migrations!
:::

## Identifying Agent VMs in OpenStack/PCD

As of v0.5.0, an agent's OpenStack/PCD instance name is derived from the primary vJailbreak VM's name — `<primary-vm-name>-vjailbreak-agent-<hash>` — so an agent VM can be traced back to its primary vJailbreak VM directly from the OpenStack/PCD console. This name is set automatically and is not user-editable.

## Agent Node Sizing and Migration Capacity

:::caution
The sizing recommendations below apply to **agent nodes only**. The primary vJailbreak VM hosts additional services (controller, UI, Prometheus, Grafana, etc.) in addition to running migrations, and therefore requires separate capacity planning with additional overhead. Agent nodes are dedicated worker nodes that primarily run migration pods.
:::

Each migration running on an agent node consumes the following resources:

| Resource | Request | Limit |
|----------|---------|-------|
| CPU | 1 core | 2 cores |
| Memory | 2 GiB | 5 GiB |
| Ephemeral Storage | 3 GiB | 3 GiB |

These are the values the appliance ships with in the `vjailbreak-settings` ConfigMap (`V2V_HELPER_POD_*`). If you change them, redo the calculations below with your values. See [vJailbreak Settings](../vjailbreak_settings/).

### Calculating Concurrent Migrations per Agent

The number of concurrent migrations an agent node can handle depends on its available resources. While Kubernetes uses **resource requests** for scheduling decisions, the actual resource consumption during migration is closer to the **limits**. Therefore, consider both when planning capacity:

**Scheduling Capacity (based on requests):**
- Maximum Concurrent Migrations = min(Available CPU / 1 core, Available Memory / 2 GiB, Available Storage / 3 GiB)

**Actual Runtime Capacity (based on limits):**
- Maximum Concurrent Migrations = min(Available CPU / 2 cores, Available Memory / 5 GiB, Available Storage / 3 GiB)

For safe capacity planning, use the **limits-based calculation** to ensure migrations have sufficient resources during peak usage.

### Recommended Agent Flavors

Below are recommended OpenStack flavors for agent nodes based on desired migration capacity. Reserve approximately **20-25% of resources** for system overhead (OS, k3s, monitoring, etc.):

| Agent Flavor | vCPUs | RAM | Storage | Concurrent Migrations (per agent) | Use Case |
|--------------|-------|-----|---------|-----------------------------------|----------|
| **Small** | 8 | 16 GiB | 60 GiB | 2 | Small-scale migrations, testing |
| **Medium** | 16 | 32 GiB | 100 GiB | 4-5 | Standard production workloads |
| **Large** | 32 | 64 GiB | 200 GiB | 9-10 | High-throughput migrations |
| **X-Large** | 48 | 96 GiB | 300 GiB | 14-15 | Maximum parallel migrations |

:::note
Agent nodes require a **minimum of 60 GiB disk storage**. Flavors with less than 60 GiB are not supported.
:::

**Example Calculation for Medium Flavor (16 vCPU, 32 GiB RAM):**
- Available CPU after overhead: ~12 cores → 12 / 2 = 6 migrations
- Available Memory after overhead: ~24 GiB → 24 / 5 = 4 migrations (rounded down)
- **Effective capacity: 4 concurrent migrations** (limited by memory)

### Best Practices

- **Network bandwidth** is often the bottleneck. Monitor network utilization and adjust agent count/size accordingly.
- **Storage I/O** on the agent node should be sufficient for temporary disk operations during migration.
- Start with **Medium** flavors and scale up based on observed resource utilization and network capacity.
- Distribute migrations across multiple smaller agents rather than one large agent for better fault tolerance.
- Monitor agent resource usage via the vJailbreak dashboard or Prometheus metrics to optimize sizing.

Agent nodes can be scaled down by selecting the agent and using the "Scale Down" button.

## Scaling in L2-Only Networks (PCD)

Agent scale-up **is supported** in L2-only network environments in PCD.

### How it works

1. **vJailbreak recognises the L2-only network** and creates the agent VM on it without asking PCD to assign an IP address.
2. **The agent VM waits for its IP address.** On first boot it waits for the external DHCP server on that network to give it an IP address and a default route. It keeps retrying every minute for as long as it takes, so a slow lease is not a problem.
3. **The agent joins vJailbreak.** As soon as the guest has an IP address, the agent setup runs and the agent joins the primary vJailbreak VM. Everything it needs is already built into the image, so it does not require internet access.
4. **The agent becomes available.** While the agent is still coming up, the Agents tab shows no IP address for it. Once it reports `Ready`, its IP address appears and it starts picking up migrations.

:::note
If an agent stays in `VMCreated` and never becomes `Ready`, the guest most likely never received a DHCP lease or a default route. Log in on the agent VM console with the **Agent Password** and check `/var/log/pf9-install.log` — the wait loop logs which of the two conditions is still missing.
:::

## Logging into Agent VMs

Agent VMs accept the same SSH key as the primary vJailbreak VM. See [SSH Access](../../../introduction/getting_started/#ssh-access-3-scenarios).
- **Username**: `ubuntu`
- **Password**: the **Agent Password** you set in the **Scale Up** form, or in the **Reprovision** dialog when you reprovision the agent. It must be at least 8 characters and at most 72 bytes. The password is applied to the agent through cloud-init and is not stored, so reprovisioning asks for a new one.
- If the agent has no password, SSH password login on it is disabled; use the key from **Settings** → **Global Settings** → **SSH Access**.

:::note
VDDK libraries are automatically synced from the primary vJailbreak VM to all agent nodes. You only need to upload VDDK to the primary vJailbreak VM.
:::
