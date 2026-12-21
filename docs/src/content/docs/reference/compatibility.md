---
title: vJailbreak Compatibility
description: A list of supported VMware and operating system versions.
---

The following is a list of systems vJailbreak has been validated with. Please reach out to us to report any issues or to add support for additional versions.

## VMware

* VMware vCenter Server 6.7
* VMware vCenter Server 7.0
* VMware vCenter Server 8.0

## Operating System

The list of operating systems is large and while we have attempted
to test some of them, there are still gaps specifically with the older
versions. This list is expected to grow over time and we will continue to
add support for additional versions. Verified implies it has been tested and converted, whereas expected means it has not been tested but is expected to work.

:::note
Migration of VMs with 32-bit operating systems is not supported.
:::


| Operating System | Platform | Verified | Expected |
| :--- | :--- | :--- | :--- |
| AlmaLinux | linux/amd64 | No | Yes |
| Amazon Linux 2 | linux/amd64 | No | Yes |
| CentOS 4/5 | linux/i386 | No | Yes |
| CentOS 4 | linux/amd64 | No | Yes |
| CentOS 5 | linux/amd64 | Yes | Yes |
| CentOS 6  | linux/amd64 | Yes | Yes |
| CentOS 7 | linux/amd64 | Yes | Yes |
| CentOS 8 | linux/amd64 | Yes | Yes |
| CentOS 9 | linux/amd64 | Yes | Yes |
| CentOS Stream 10 | linux/amd64 | No | Yes |
| Debian GNU/Linux 8 (64-bit) | linux/amd64 | Yes | Yes |
| Debian 12 | linux/amd64 | Yes | Yes |
| FreeBSD 14 | bsd/amd64 | Yes | Yes |
| Microsoft Windows 11 | windows/amd64 | Yes | Yes |
| Microsoft Windows 11 Enterprise | windows/amd64 | Yes | Yes |
| Microsoft Windows Server 2012 | windows/amd64 | Yes | Yes |
| Microsoft Windows Server 2016 | windows/amd64 | Yes | Yes |
| Microsoft Windows Server 2019 | windows/amd64 | Yes | Yes |
| Microsoft Windows Server 2022 | windows/amd64 | Yes | Yes |
| Microsoft Windows Server 2025 | windows/amd64 | Yes | Yes |
| Oracle Linux 7 | linux/amd64 | Yes | Yes |
| Oracle Linux 8 | linux/amd64 | Yes | Yes |
| Red Hat Enterprise Linux 10 | linux/amd64 | Yes | Yes |
| Red Hat Enterprise Linux 8 | linux/amd64 | Yes | Yes |
| Red Hat Enterprise Linux 9 | linux/amd64 | Yes | Yes |
| Red Hat Enterprise Linux 7 | linux/amd64 | Yes | Yes |
| Red Hat Enterprise Linux 5 | linux/amd64 | No | Yes |
| Red Hat Enterprise Linux 4 | linux/amd64 | No | Yes |
| Red Hat Enterprise Linux CoreOS (RHCOS) - immutable OS | linux/amd64 | No | No |
| Rocky 8 | linux/amd64 | Yes | Yes |
| Rocky 9 | linux/amd64 | Yes | Yes |
| Rocky 10 | linux/amd64 | Yes | Yes |
| SUSE Linux Enterprise 12 | linux/amd64 | No | No |
| SUSE Linux Enterprise 15 <sup>[2]</sup> | linux/amd64 | Yes | Yes |
| Ubuntu Linux 14 | linux/amd64 | Yes | Yes |
| Ubuntu Linux 15 | linux/amd64 | Yes | Yes |
| Ubuntu Linux 16 | linux/amd64 | Yes | Yes |
| Ubuntu Linux 17 | linux/amd64 | Yes | Yes |
| Ubuntu Linux 18.04 <sup>[1]</sup> | linux/amd64 | Yes | Yes <sup>[1]</sup> |
| Ubuntu Linux 20.04 | linux/amd64 | Yes | Yes |
| Ubuntu Linux 22.04 | linux/amd64 | Yes | Yes |
| Ubuntu Linux 24.04 | linux/amd64 | Yes | Yes |
| VMware Photon OS | linux/amd64 | No | No |

[1] Network (IP and MAC) preservation is not expected to work (manual network setup may be needed after migration).

[2] Except SUSE Linux Enterprise High Performance Computing (SLE HPC) 15 and later, which virt-v2v does not recognize, so the conversion fails after the disk copy. SLE HPC 12 converts as SLES.


