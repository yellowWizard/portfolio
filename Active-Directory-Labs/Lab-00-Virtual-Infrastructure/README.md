# Lab 0: Virtual Infrastructure & Network Foundation

## Overview
Before touching Active Directory, this lab sets up the isolated Linux KVM (`libvirt` / `virt-manager`) environment for **YellowWizardLab**. It gives us two NAT-mode virtual networks and seven clean VMs to support the multi-site AD, Windows/Linux endpoint, and hybrid Entra ID labs that follow.

## What Changed
* Created two isolated NAT virtual networks (`HQ-LAN` and `Branch-LAN`) with DHCP disabled and manual startup so IP addressing stays static and predictable.
* Provisioned seven baseline VMs using paravirtualized `VirtIO` storage and network drivers (4 Windows Server VMs, 2 Windows 11 Pro clients, and 1 Fedora Workstation).
* Left extra uninitialized data disks attached to `DC02` (2×10 GB) and `SRV01` (1×40 GB), ready to be formatted in later labs.

## Configuration

### Virtual Networks

| Network Name | Mode | Subnet | Gateway | DHCP | Autostart |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`HQ-LAN`** | NAT | `10.10.10.0/24` | `10.10.10.1` | Disabled | Manual start |
| **`Branch-LAN`** | NAT | `10.20.20.0/24` | `10.20.20.1` | Disabled | Manual start |

### Virtual Machine Inventory

| VM | Planned Role | Operating System | vCPU | RAM | Disks (VirtIO) | NIC / Network |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`DC01`** | Forest Root DC | Windows Server 2025 Desktop Experience | 2 | 4 GB | 60 GB OS | `virtio` / `HQ-LAN` |
| **`DC02`** | Replica DC | Windows Server 2025 Desktop Experience | 2 | 4 GB | 60 GB OS + 2×10 GB uninitialized | `virtio` / `HQ-LAN` |
| **`SRV01`** | File Server / Router / Entra Connect | Windows Server 2025 Desktop Experience | 2 | 4 GB | 60 GB OS + 1×40 GB uninitialized | `virtio` / `HQ-LAN` |
| **`DC03`** | Branch DC (Milan) | Windows Server 2025 Desktop Experience | 2 | 4 GB | 60 GB OS | `virtio` / `Branch-LAN` |
| **`CLIENT01`** | Standard Windows Client | Windows 11 Pro | 2 | 4 GB | 60 GB OS | `virtio` / `HQ-LAN` |
| **`CLIENT02`** | Kiosk Windows Client | Windows 11 Pro | 2 | 4 GB | 60 GB OS | `virtio` / `HQ-LAN` |
| **`CLIENT03`** | Linux Workstation | Fedora Workstation | 2 | 4 GB | 60 GB OS | `virtio` / `HQ-LAN` |

## Screenshots
*No screenshots for this baseline lab — just the initial hypervisor network and VM provisioning.*

## Notes & Gotchas
* **Static-only networks:** Both virtual networks have DHCP disabled and start manually, so make sure to bring them up before booting the VMs.
* **Staged disks:** The extra disks on `DC02` and `SRV01` are intentionally left uninitialized here and get partitioned when those servers are actually configured.
* **VirtIO drivers:** Windows VMs required the `virtio-win` ISO (`viostor` during setup and `virtio-win-guest-tools` post-install) for storage, networking, QEMU Guest Agent, and SPICE; Fedora (`CLIENT03`) uses built-in kernel drivers.
