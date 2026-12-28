# Lab 3: Replica DC (`DC02`), Isolated Storage, DNS Redundancy & FSMO Transfer

## Overview
Gets `yellowwizardlab.local` off a single Domain Controller by bringing up **`DC02`** as a replica DC, DNS server, and Global Catalog. This lab also separates `DC02`'s AD DS files onto dedicated disks, cross-registers DNS across `HQ-LAN` (Windows and Linux), and balances the FSMO roles between both DCs.

## What Changed
* Promoted **`DC02`** (`10.10.10.11/24`) as a replica DC, **DNS Server**, and **Global Catalog (GC)** in `Default-First-Site-Name`.
* Split AD DS storage off `C:` on `DC02` using the two 10 GB VirtIO GPT/NTFS disks provisioned in Lab 0:
  * `E:` (`ADDS_DB_Logs`) → `E:\NTDS` and `E:\Logs`
  * `F:` (`ADDS_SYSVOL`) → `F:\SYSVOL`
* Replicated AD-integrated forward (`yellowwizardlab.local`, `_msdcs.yellowwizardlab.local`) and reverse (`10.10.10.in-addr.arpa`) DNS zones to `DC02`, with forwarder `8.8.8.8`.
* Cross-registered DNS on both DCs (partner as Preferred, self as Alternate) and pointed the member server and all clients to `DC01` and `DC02`.
* Gracefully transferred **PDC Emulator** and **RID Master** from `DC01` to `DC02` via `dsa.msc`.

## Configuration

### IP & DNS Matrix (`HQ-LAN` — `10.10.10.0/24`)

| Host | Role / OS | IPv4 | Gateway | Preferred DNS | Alternate DNS |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `DC01` | Forest Root DC, DNS, GC | `10.10.10.10/24` | `10.10.10.1` | `10.10.10.11` (`DC02`) | `10.10.10.10` (`DC01`) |
| `DC02` | Replica DC, DNS, GC | `10.10.10.11/24` | `10.10.10.1` | `10.10.10.10` (`DC01`) | `10.10.10.11` (`DC02`) |
| `SRV01` | File / Member Server | `10.10.10.20/24` | `10.10.10.1` | `10.10.10.10` | `10.10.10.11` |
| `CLIENT01` | Win11 Pro (Standard) | `10.10.10.100/24` | `10.10.10.1` | `10.10.10.10` | `10.10.10.11` |
| `CLIENT02` | Win11 Pro (Kiosk) | `10.10.10.101/24` | `10.10.10.1` | `10.10.10.10` | `10.10.10.11` |
| `CLIENT03` | Fedora Workstation | `10.10.10.102/24` | `10.10.10.1` | `10.10.10.10` | `10.10.10.11` |

### FSMO Role Placement

| FSMO Role | Scope | Before | After | Transfer Method |
| :--- | :--- | :--- | :--- | :--- |
| **PDC Emulator** | Domain | `DC01` | **`DC02`** | Graceful GUI (`dsa.msc`) |
| **RID Master** | Domain | `DC01` | **`DC02`** | Graceful GUI (`dsa.msc`) |
| **Infrastructure Master** | Domain | `DC01` | `DC01` | Unchanged (verified in `dsa.msc`) |
| **Domain Naming Master** | Forest | `DC01` | `DC01` | Unchanged (verified in `domain.msc`) |
| **Schema Master** | Forest | `DC01` | `DC01` | Unchanged (not modified in this lab) |

## Screenshots

| Preview | Description |
| :--- | :--- |
| ![DC02 isolated storage disks](screenshots/01-dc02-diskmgmt-isolated-storage.png) | [`01-dc02-diskmgmt-isolated-storage.png`](screenshots/01-dc02-diskmgmt-isolated-storage.png) — Disk Management on `DC02` showing GPT/NTFS volumes `E:` (`ADDS_DB_Logs`) and `F:` (`ADDS_SYSVOL`). |
| ![DC02 promotion paths](screenshots/02-dc02-promotion-paths.png) | [`02-dc02-promotion-paths.png`](screenshots/02-dc02-promotion-paths.png) — Promotion wizard overriding default paths to `E:\NTDS`, `E:\Logs`, and `F:\SYSVOL`. |
| ![FSMO roles after transfer](screenshots/03-aduc-fsmo-after-transfer.png) | [`03-aduc-fsmo-after-transfer.png`](screenshots/03-aduc-fsmo-after-transfer.png) — ADUC **Operations Masters** confirming `DC02.yellowwizardlab.local` as **PDC Emulator**. |

## Notes & Gotchas
* **Avoiding DNS islands:** Setting each DC's Preferred DNS to its partner (and Alternate to itself) stops a rebooted DC from pointing only at its own local DNS and stalling replication.
* **Infrastructure Master + GC:** Leaving `Infrastructure Master` on `DC01` (which is also a Global Catalog) isn't an issue here since this is a single-domain forest—every object is already in the local domain partition.


