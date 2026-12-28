# Lab 1: Small-Agency Forest Root (`DC01`), DNS & Member Joins

## Overview
Moves **YellowWizardLab** (a small creative studio in Florence) off standalone workgroup machines onto a centralized Active Directory domain (`yellowwizardlab.local`). This gives us a working first Domain Controller, forward and reverse DNS, two domain-joined machines (`SRV01` and `CLIENT01`), initial user accounts, and basic SMB shares.

## What Changed
* Promoted **`DC01`** as the forest root Domain Controller, DNS server, and Global Catalog for `yellowwizardlab.local`.
* Set up forward and reverse DNS resolution (`10.10.10.in-addr.arpa`) with PTR records for the initial hosts.
* Assigned static IPv4 settings and joined **`SRV01`** (file server) and **`CLIENT01`** (Windows 11 workstation) to the domain.
* Created five baseline user accounts in the default `Users` container (including `svc_backup`, added to `Administrators`).
* Initialized `SRV01`'s 40 GB VirtIO disk as GPT/NTFS (`E:`, label `Data`) and created two SMB shares (`DesignProjects` and `SalesContracts`) with `Authenticated Users: Full Control` at the share layer and direct NTFS **Modify** access per user.

## Configuration

### Static IPv4 & DNS Addressing

| Host | Role | OS | IPv4 / CIDR | Gateway | Preferred DNS |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `DC01` | Forest Root DC, DNS, GC | Windows Server 2025 | `10.10.10.10/24` | `10.10.10.1` | `127.0.0.1` |
| `SRV01` | Member File Server | Windows Server 2025 | `10.10.10.20/24` | `10.10.10.1` | `10.10.10.10` |
| `CLIENT01` | Standard Workstation | Windows 11 Pro | `10.10.10.100/24` | `10.10.10.1` | `10.10.10.10` |

### Initial User Inventory (Default `Users` Container)

| Display Name | Logon Name (`sAMAccountName`) | Notes |
| :--- | :--- | :--- |
| Marco Rossi | `marco.rossi` | Standard domain user |
| Elena Bianchi | `elena.bianchi` | Standard domain user |
| Luca Verdi | `luca.verdi` | Standard domain user |
| Sara Neri | `sara.neri` | Standard domain user |
| Backup Service | `svc_backup` | Member of `Administrators` |

### Storage & Legacy SMB Shares (`SRV01`)
* **Volume:** 40 GB VirtIO disk, GPT, NTFS, drive **`E:`** (`Data`).
* **Share permissions:** Replaced default `Everyone` (Read) with `Authenticated Users` (**Full Control**) so NTFS handles all granular access.
* **NTFS inheritance:** Disabled on both folders (converted to explicit, `BUILTIN\Users` removed, `SYSTEM` and `Administrators` kept at **Full Control**).

| Local Path | SMB Path | Direct NTFS **Modify** Access |
| :--- | :--- | :--- |
| `E:\DesignProjects` | `\\SRV01\DesignProjects` | `marco.rossi`, `elena.bianchi` |
| `E:\SalesContracts` | `\\SRV01\SalesContracts` | `luca.verdi` |

## Screenshots

| Preview | Description |
| :--- | :--- |
| ![Baseline ADUC users](screenshots/01-dc01-aduc-baseline-users.png) | [`01-dc01-aduc-baseline-users.png`](screenshots/01-dc01-aduc-baseline-users.png) — Default `Users` container with the five initial accounts before the Lab 2 OU cleanup. |
| ![DNS records and monitoring](screenshots/02-dc01-dns-records-monitoring.png) | [`02-dc01-dns-records-monitoring.png`](screenshots/02-dc01-dns-records-monitoring.png) — `10.10.10.in-addr.arpa` PTR records and DNS Monitoring showing **PASS**. |
| ![SMB allow and deny check](screenshots/03-client01-smb-allow-deny.png) | [`03-client01-smb-allow-deny.png`](screenshots/03-client01-smb-allow-deny.png) — `CLIENT01` SMB check as `marco.rossi`: write works in `DesignProjects`, **Access Denied** on `SalesContracts`. |

## Notes & Gotchas
* **NTFS defaults on new disks:** A freshly formatted NTFS root grants `BUILTIN\Users` broad permissions by default. Disable inheritance and drop `Users` right away, or users will get unintended access to folders like `SalesContracts`.
* **Share vs. NTFS permissions:** Windows applies whichever permission is stricter. Leaving `Everyone: Read` at the share layer would override NTFS `Modify` and block writes.
* **Missing PTR records:** If you spin up the reverse lookup zone right around the time machines join, check `10.10.10.in-addr.arpa` and refresh the `A` record's *Update associated pointer (PTR) record* checkbox if anything's missing.
* **Intentional technical debt for later labs:**
  * Single DC (`DC01`) keeping `NTDS`/`SYSVOL` on `C:` (fixed in **Lab 3**).
  * Flat default `Users`/`Computers` containers and direct user NTFS ACLs (refactored into OUs and AGDLP in **Lab 2**).
  * Privileged static-password service account `svc_backup` (replaced with a gMSA in **Lab 4**).
