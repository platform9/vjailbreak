---
title: IPv6 Migration
description: How vJailbreak migrates guest IPv6 addresses with Preserve IPv6, what the OpenStack port and the guest look like afterward, and the limits of SLAAC subnets.
---

vJailbreak can carry a VM's IPv6 addresses to PCD in the same way it carries IPv4 addresses. This page covers what to expect for IPv6. For IPv4, and for the settings both families share, see [One-Stop Migration Networking](../networking-101/).

:::caution[Beta]
**Preserve IPv6** is a beta feature. It is off by default. IPv6 on L2 (non-routed) networks is not supported in the latest release.
:::

## How IPv6 migration works

IPv6 has one choice: **preserve** the VM's IPv6 addresses or **don't preserve** them. There is no IPv6 customization:

- **Assign IP** accepts IPv4 addresses only. Entering an IPv6 address shows: "Assign IP accepts IPv4 only. The VM's own IPv6 addresses (…) are carried over by Preserve IPv6."
- You cannot type a new IPv6 address or choose one. vJailbreak either keeps the addresses the VM already has, or lets PCD assign one when **Fallback to DHCP** allows it.

With **Preserve IPv6** on, each IPv6 address follows the same rules as IPv4: **Preserve IP**, **Preserve MAC** and **Fallback to DHCP** apply to it exactly as they do to an IPv4 address. The one difference comes from PCD itself: subnets that assign addresses automatically (SLAAC and DHCPv6-stateless) can hold only one address per port. See [IPv6 subnet types](#ipv6-subnet-types).

## Settings

| Setting | Where | What it controls |
| --- | --- | --- |
| **Preserve IPv6** (global) | **Global Settings** → **Advanced**. Key `PRESERVE_IPV6` in the `vjailbreak-settings` ConfigMap, default `false` | The default for every migration |
| **Preserve IPv6** (per migration) | Migration form → **Migration Options** → **Network and IP behavior**, after **Fallback to DHCP** | Overrides the global setting for this migration. Until you change it, the migration follows the global setting |
| **Preserve IP** | Per NIC, in **Assign IP** | Keep the source addresses (IPv4 and, with Preserve IPv6 on, IPv6) |
| **Preserve MAC** | Per NIC | Keep the source MAC. On SLAAC and DHCPv6-stateless subnets, keeping an IPv6 address depends on it |
| **Fallback to DHCP** | Migration form | On: an address that cannot be kept is replaced by one PCD assigns. Off: the migration fails instead |
| **Persist source network interfaces** | Migration form | Restore the guest's own network configuration, including IPv6, on first boot |

The per-migration value is also saved in migration templates, prefilled on **Retry**, and shown as **Preserve IPv6** on the migration's details page. It is disabled when **Data only (no VM creation)** is selected.

When a migration starts, vJailbreak fixes its Preserve IPv6 value. Changing the global setting later does not affect migrations that already started.


## Which addresses are migrated

With Preserve IPv6 on, vJailbreak collects every global and unique-local IPv6 address that VMware Tools reports for the NIC, whatever its origin (static, DHCPv6, SLAAC or privacy). On a DHCPv6-stateful or Default subnet, a NIC with several IPv6 addresses keeps all of them. On a SLAAC or DHCPv6-stateless subnet, only the MAC-derived address can be kept; see [IPv6 subnet types](#ipv6-subnet-types).

These are **never** migrated:

- IPv6 link-local (`fe80::/10`), loopback, multicast and unspecified addresses.
- IPv4 link-local (`169.254.0.0/16`, APIPA), loopback, multicast and unspecified addresses.

A NIC whose only addresses are of these kinds counts as having no IP. The prefix length comes from VMware Tools; when Tools does not report it, `/64` is used.

## IPv6 subnet types

PCD subnets come in different IPv6 address modes, and the mode decides which addresses a port can hold:

| Subnet address mode | Which IPv6 addresses a port can hold |
| --- | --- |
| **DHCPv6-stateful**, or no address mode (Default) | Any address in the subnet's range, like IPv4 |
| **SLAAC** or **DHCPv6-stateless** | Only the address PCD derives from the port's MAC (EUI-64). PCD adds this address to every port on the subnet, and rejects any other address |

A subnet counts as SLAAC or DHCPv6-stateless when either its IPv6 address mode or its IPv6 router advertisement (RA) mode is set to SLAAC or DHCPv6-stateless.

So on a SLAAC or DHCPv6-stateless subnet, an IPv6 address can be kept only if it is the MAC-derived address of the same MAC, and **Preserve MAC** is on.

:::note
On a SLAAC or DHCPv6-stateless subnet, PCD adds the MAC-derived IPv6 address to **every** port, even when Preserve IPv6 is off and even on a port created with no address. vJailbreak cannot prevent this.
:::

## Table of scenarios

Preserve IPv6 is **on** in every scenario except G.

| Scenario | Preserve IP | Preserve MAC | Fallback to DHCP | IPv6 result | Details |
| --- | --- | --- | --- | --- | --- |
| **A** — Keep IPv4 and IPv6 on a DHCPv6-stateful or Default subnet | **On** | On | Off | Same IPv6 addresses | [Scenario A →](#a--keep-the-same-ipv4-and-ipv6-addresses) |
| **B** — SLAAC subnet, the VM already uses its MAC-derived address | **On** | **On** | Either | Same address (MAC-derived) | [Scenario B →](#b--slaac-subnet-the-vm-uses-its-mac-derived-address) |
| **C** — SLAAC subnet, the VM has another IPv6 address | **On** | Either | **Off** | Migration cannot start | [Scenario C →](#c--slaac-subnet-the-address-cannot-be-kept-fallback-off) |
| **D** — Same as C, but accept a PCD address | **On** | Either | **On** | PCD-assigned MAC-derived address | [Scenario D →](#d--slaac-subnet-the-address-cannot-be-kept-fallback-on) |
| **E** — Re-address everything with DHCP | Off | Either | **On** | PCD-assigned, in the source's address families | [Scenario E →](#e--re-address-with-dhcp) |
| **F** — Assign a new IPv4 address | Off | Either | Either | No IPv6 kept | [Scenario F →](#f--assign-a-new-ipv4-address) |
| **G** — Preserve IPv6 off (default) | Any | Any | Any | No IPv6 requested | [Scenario G →](#g--preserve-ipv6-off) |
| **H** — NIC with no usable address | **On** | Either | Either | Empty port | [Scenario H →](#h--the-nic-has-no-usable-address) |

---

## A — Keep the same IPv4 and IPv6 addresses

**Use this when**

- The destination network has a **DHCPv6-stateful** or **Default** IPv6 subnet that contains the source IPv6 addresses, and an IPv4 subnet that contains the source IPv4 address.

**Settings**

| Setting | Value |
| --- | --- |
| Preserve IPv6 | On |
| Preserve IP | On |
| Preserve MAC | On (Off also works on these subnets) |
| Fallback to DHCP | Off if a changed address should stop the migration; on to accept a PCD address instead |
| Persist source network interfaces | On |

**What you get**

- **OpenStack port:** the same IPv4 and IPv6 addresses.
- **Port MAC:** the same MAC, or a new one with Preserve MAC off.
- **Inside the guest:** see [Inside the guest](#inside-the-guest).

:::caution
If an address fits no subnet of the destination network, or is already in use, the migration fails with Fallback to DHCP off, as for IPv4. With Fallback to DHCP on, only the family that cannot be kept is replaced by a PCD-assigned address; the other family is kept.
:::

## B — SLAAC subnet, the VM uses its MAC-derived address

**Use this when**

- The destination IPv6 subnet is **SLAAC** or **DHCPv6-stateless**, and the source VM's IPv6 address is the one derived from its MAC on the same `/64` prefix.

**Settings**

| Setting | Value |
| --- | --- |
| Preserve IPv6 | On |
| Preserve IP | On |
| Preserve MAC | **On** — required |
| Fallback to DHCP | Your choice |

**What you get**

- **OpenStack port:** the same MAC-derived IPv6 address. PCD adds it to the port because the MAC is the same.
- **Inside the guest:** the address comes from router advertisements, as it did on the source.

Other IPv6 addresses on the same NIC, such as privacy addresses, are not migrated in this case; the migration records a notice for them.

## C — SLAAC subnet, the address cannot be kept (Fallback off)

**Use this when**

- You want to know why **Start** or **Retry** is disabled.

This happens when Preserve IPv6 is on, Fallback to DHCP is off, and a VM has an IPv6 address inside a SLAAC or DHCPv6-stateless subnet that is not the MAC-derived address the subnet allows (a static address, a privacy address, or any address with Preserve MAC off), and the NIC does not also have its MAC-derived address in that subnet. If it does, [Scenario B](#b--slaac-subnet-the-vm-uses-its-mac-derived-address) applies instead.

**What you see**

- The subnet warning ends with: "Fallback to DHCP is off, so the migration will fail. Turn it on to get a PCD-assigned address, or turn off Preserve IPv6."
- **Start** and **Retry** are disabled with the tooltip: "This combination will make the migration fail. Turn on Fallback to DHCP, or turn off Preserve IPv6."

**What to do**

- Turn on **Fallback to DHCP** ([Scenario D](#d--slaac-subnet-the-address-cannot-be-kept-fallback-on)), or turn off **Preserve IPv6** ([Scenario G](#g--preserve-ipv6-off)), or map the NIC to a network with a DHCPv6-stateful or Default IPv6 subnet ([Scenario A](#a--keep-the-same-ipv4-and-ipv6-addresses)).

## D — SLAAC subnet, the address cannot be kept (Fallback on)

**Use this when**

- Same situation as Scenario C, and a PCD-assigned IPv6 address is acceptable.

**Settings**

| Setting | Value |
| --- | --- |
| Preserve IPv6 | On |
| Preserve IP | On |
| Preserve MAC | Either |
| Fallback to DHCP | **On** |

**What you get**

- **OpenStack port:** the IPv4 address is kept; the IPv6 address is the MAC-derived address PCD assigns (from the new MAC if Preserve MAC is off).
- **Inside the guest:** the IPv6 address comes from router advertisements.
- The migration records a notice that the source IPv6 address could not be kept and which address PCD assigned.

## E — Re-address with DHCP

**Use this when**

- You want PCD to assign every address.

**Settings**

| Setting | Value |
| --- | --- |
| Preserve IP | Off |
| IP address box | Empty |
| Fallback to DHCP | **On** |

**What you get**

- **OpenStack port:** PCD-assigned addresses in the **same address families as the source NIC**. A source with IPv4 and IPv6 gets both; a source with IPv4 only gets IPv4 only. A NIC with no usable source address gets IPv4, plus IPv6 when Preserve IPv6 is on. With Preserve IPv6 off, the port never gets an IPv6 address from DHCP (except the MAC-derived address on SLAAC subnets).
- vJailbreak requests one specific subnet per family. If that subnet has no free address, the next subnet of the same family is used. DHCPv6-stateful and Default subnets are preferred over SLAAC subnets.
- **Inside the guest:** DHCP for IPv4; DHCPv6 or router advertisements for IPv6.

## F — Assign a new IPv4 address

**Use this when**

- You type a new IPv4 address in **Assign IP**.

**What you get**

- **OpenStack port:** the typed IPv4 address only. The source IPv6 addresses are not migrated, because Assign IP is IPv4-only (on SLAAC subnets PCD still adds the MAC-derived IPv6 address).
- **Inside the guest:** as described for IPv4 in [Scenario B of One-Stop Migration Networking](../networking-101/#b--assign-a-specific-new-ip-address).

## G — Preserve IPv6 off

**Use this when**

- You don't need IPv6 on the migrated VM. This is the default.

**What you get**

- **OpenStack port:** no IPv6 address is requested. A DHCP port on a dual-stack network gets IPv4 only. On SLAAC or DHCPv6-stateless subnets, PCD still adds the MAC-derived IPv6 address.
- A NIC that has only IPv6 addresses gets a port with no address when Preserve IP is on.
- **Inside the guest:** vJailbreak writes no IPv6 addresses. On RHEL 7 and later with **Persist source network interfaces** off, the guest's network connections are switched to automatic IPv6, as described in [Inside the guest](#inside-the-guest). On a SLAAC or DHCPv6-stateless subnet, where PCD still adds the MAC-derived address, a guest that uses temporary (privacy) addresses keeps using them, and PCD drops that traffic.

## H — The NIC has no usable address

**Use this when**

- A NIC's only addresses are link-local (`fe80::`, `169.254.x.x`), or VMware Tools reports no address for it.

**What you get**

- With **Preserve IP** on, the port is created **with no address**, whatever Fallback to DHCP is set to. On SLAAC or DHCPv6-stateless subnets, PCD still adds the MAC-derived IPv6 address.
- A NIC with a routable address plus a `169.254.x.x` alias keeps the routable address.
- **Inside the guest:** nothing is written for that NIC.

---

## Inside the guest

With Preserve IPv6 on, when the migrated VM gets IPv6 addresses, vJailbreak first makes the guest use MAC-derived interface identifiers and turns off temporary (privacy) addresses. PCD's port security only lets through traffic from the port's own addresses, so randomly generated identifiers would have all IPv6 traffic dropped. On Linux this is set through sysctl and NetworkManager; on Windows through `Set-NetIPv6Protocol`.

**With Persist source network interfaces on**, the guest's own configuration is restored:

| Source address | Linux | Windows |
| --- | --- | --- |
| Static IPv6 | Configured statically, with its gateway | Restored statically, with its gateway and DNS |
| Other preserved IPv6 (DHCPv6, SLAAC on a non-automatic subnet) | Configured statically | Left to router advertisements and DHCPv6 |
| On a SLAAC/DHCPv6-stateless subnet, or PCD-assigned | Left to router advertisements and DHCPv6 | Left to router advertisements and DHCPv6 |

On Linux this covers netplan, NetworkManager, RHEL `ifcfg`, SUSE `wicked` and Debian `/etc/network/interfaces`. Only the first fallback NIC gets the IPv6 default route.

**With Persist source network interfaces off:**

- **Ubuntu with netplan:** vJailbreak writes static IPv6 addresses with a default route (`::/0`) via the subnet's gateway, `dhcp6` for DHCP addresses (router advertisements only on SLAAC subnets), and accepts router advertisements on every NIC with IPv6.
- **RHEL 7 and later:** every NetworkManager connection is switched to automatic IPv6 (`ipv6.method auto`), so a preserved static IPv6 address is not pinned in the guest; it relies on router advertisements or DHCPv6.

:::caution
On a subnet with no IPv6 address mode (Default), PCD sends no router advertisements and offers no DHCPv6. A guest that configures IPv6 automatically then gets no IPv6 default route, and usually no address. Keep **Persist source network interfaces** on for such subnets, especially for RHEL guests. vJailbreak records a warning notice for these subnets.
:::

**Gateway:** a static IPv6 address gets the IPv6 subnet's gateway. Automatically configured guests get their default route only from router advertisements, which PCD sends only on subnets with an address mode and a router.

## Checking the result

- **Subnet warning in the migration form:** when an IPv6 address cannot be kept, the form shows "N IPv6 address(es) cannot be kept on destination network …" with the reason. With Fallback to DHCP on, the migration gets a PCD-assigned IPv6 address instead; without it, it fails.
- **Details page:** the **Preserve IPv6** row shows **Enabled** when IPv6 was preserved, and **N/A** otherwise.
- **Per-NIC results:** with Preserve IPv6 on, each NIC's IPv6 outcome (preserved, replaced by a PCD address, or not migrated) is recorded in the migration's `status.networkNotices` (up to 50 entries). The UI does not show them yet; read them with:

  ```bash
  kubectl -n migration-system get migration <migration-name> -o yaml
  ```

## Limitations

- **Beta:** Preserve IPv6 may change between releases.
- **No IPv6 customization:** you cannot assign a new IPv6 address. Only the VM's own addresses are kept, or PCD assigns one.
- **SLAAC and DHCPv6-stateless subnets** hold only the MAC-derived address, and PCD adds it to every port, even when Preserve IPv6 is off.
- **Cluster Conversion** follows the global Preserve IPv6 setting, and does not block Start when an IPv6 address cannot be kept on a SLAAC subnet.
- **L2 (non-routed) networks:** IPv6 on L2 networks is not supported in the latest release.
