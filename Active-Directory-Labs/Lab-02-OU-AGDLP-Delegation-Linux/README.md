# Lab 2: OU Structure, Client Segmentation, Linux Join, Delegation & AGDLP

## Overview
Cleans up `yellowwizardlab.local` by moving away from the flat default AD containers into a structured OU layout. This lab separates **Standard Windows**, **Kiosk Windows**, and **Fedora Linux** endpoints, introduces template-based user cloning, delegates least-privilege Helpdesk rights, and replaces direct file permissions with **AGDLP** groups—all with zero WMI filters.

## What Changed
* Built the **`YellowWizardLab_Corp`** OU tree (all custom OUs protected from accidental deletion) and migrated existing users, `SRV01`, and `CLIENT01` out of the default containers. `DC01` stays in `Domain Controllers`.
* Isolated `OU=ServiceAccounts` and `OU=Templates` from active employee OUs to keep future **Microsoft Entra ID Free** sync (Lab 6) clean.
* Redirected default newly joined computers to `OU=Standard` via `redircmp` so regular PCs don't accidentally land in `OU=Kiosk`:
  ```powershell
  redircmp "OU=Standard,OU=Workstations,OU=Computers,OU=YellowWizardLab_Corp,DC=yellowwizardlab,DC=local"
  # Output: Redirection was successful.
  ```
* Joined **`CLIENT02`** (`10.10.10.101/24`), confirmed it auto-landed in `OU=Standard`, and moved it into `OU=Kiosk`.
* Joined **`CLIENT03`** (`10.10.10.102/24`, Fedora Workstation, search domain `yellowwizardlab.local`) via GNOME **Enterprise Login** (no manual `sssd.conf` edits), moved it into `OU=Linux`, and fixed its reverse DNS PTR record to `client03.yellowwizardlab.local.`.
* Created disabled template **`_Template_Design`** in `OU=Templates`, cloned it to create `giulia.conti` and `andrea.moretti` (enabled and moved to `OU=Design`), and bulk-updated all four Design accounts with `City = Firenze`, `Department = Design`, and `Company = YellowWizardLab`.
* Delegated Helpdesk rights on `OU=Users,OU=YellowWizardLab_Corp` to **`sara.neri`** (kept strictly in `Domain Users`) for password resets / forced change at next logon and reading all user info.
* Replaced direct NTFS user ACLs on `E:\DesignProjects` and `E:\SalesContracts` with **AGDLP** security groups (`GG_*` → `DL_*`), removing `Users` and direct entries while keeping `SYSTEM` and `Administrators` (inheritance disabled, converted to explicit).

## Configuration

### Organizational Unit Tree (`YellowWizardLab_Corp`)

```text
yellowwizardlab.local
├── Domain Controllers
│   └── DC01 (10.10.10.10)
└── YellowWizardLab_Corp
    ├── Users
    │   ├── Design          (marco.rossi, elena.bianchi, giulia.conti, andrea.moretti)
    │   ├── Sales           (luca.verdi)
    │   ├── IT              (sara.neri)
    │   ├── ServiceAccounts (svc_backup)
    │   └── Templates       (_Template_Design — disabled)
    ├── Computers
    │   ├── MemberServers   (SRV01)
    │   └── Workstations
    │       ├── Standard    (CLIENT01)  ← Default target for redircmp
    │       ├── Kiosk       (CLIENT02)
    │       └── Linux       (CLIENT03)
    └── Groups
        ├── RoleGroups      (GG_Design_Staff, GG_Sales_Staff, GG_IT_Helpdesk)
        └── ResourceGroups  (DL_Share_DesignProjects_Modify, DL_Share_SalesContracts_Modify)
```

### Endpoint Inventory (`HQ-LAN` — `10.10.10.0/24`)

| Host | OS / Role | IPv4 | Gateway | DNS | Target OU |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `DC01` | Windows Server (Forest Root DC / DNS) | `10.10.10.10/24` | `10.10.10.1` | `127.0.0.1` | `Domain Controllers` |
| `SRV01` | Windows Server (File Server) | `10.10.10.20/24` | `10.10.10.1` | `10.10.10.10` | `Computers\MemberServers` |
| `CLIENT01` | Windows 11 Pro (Standard) | `10.10.10.100/24` | `10.10.10.1` | `10.10.10.10` | `Computers\Workstations\Standard` |
| `CLIENT02` | Windows 11 Pro (Kiosk) | `10.10.10.101/24` | `10.10.10.1` | `10.10.10.10` | `Computers\Workstations\Kiosk` |
| `CLIENT03` | Fedora Workstation (Linux) | `10.10.10.102/24` | `10.10.10.1` | `10.10.10.10` | `Computers\Workstations\Linux` |

### User & Template Attributes (No Passwords Stored)

| Account | OU | Department | City | Company | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `marco.rossi` | `Users\Design` | `Design` | `Firenze` | `YellowWizardLab` | Active |
| `elena.bianchi` | `Users\Design` | `Design` | `Firenze` | `YellowWizardLab` | Active |
| `giulia.conti` | `Users\Design` | `Design` | `Firenze` | `YellowWizardLab` | Active (cloned) |
| `andrea.moretti` | `Users\Design` | `Design` | `Firenze` | `YellowWizardLab` | Active (cloned) |
| `luca.verdi` | `Users\Sales` | — | — | — | Active |
| `sara.neri` | `Users\IT` | — | — | — | Active (Helpdesk delegate) |
| `svc_backup` | `Users\ServiceAccounts` | — | — | — | Active (excluded from sync) |
| `_Template_Design` | `Users\Templates` | `Design` | *(blank)* | `YellowWizardLab` | Disabled (excluded from sync) |

### AGDLP Access-Control Matrix (`SRV01`)

| Global Group (`RoleGroups`) | Members | Domain Local Group (`ResourceGroups`) | Shared Path (`SRV01`) | NTFS Permission |
| :--- | :--- | :--- | :--- | :--- |
| `GG_Design_Staff` | `marco.rossi`, `elena.bianchi`, `giulia.conti`, `andrea.moretti` | `DL_Share_DesignProjects_Modify` | `E:\DesignProjects` | Modify |
| `GG_Sales_Staff` | `luca.verdi` | `DL_Share_SalesContracts_Modify` | `E:\SalesContracts` | Modify |
| `GG_IT_Helpdesk` | `sara.neri` | — | — | — |

## Screenshots

| Preview | Description |
| :--- | :--- |
| ![CLIENT02 auto-landing in Standard OU](screenshots/01-dc01-client02-autoland-standard.png) | [`01-dc01-client02-autoland-standard.png`](screenshots/01-dc01-client02-autoland-standard.png) — `CLIENT02` auto-landing in `OU=Standard` next to `CLIENT01` (`redircmp` working). |
| ![Fedora Enterprise Login join](screenshots/02-client03-enterprise-login-join.png) | [`02-client03-enterprise-login-join.png`](screenshots/02-client03-enterprise-login-join.png) — Fedora GNOME **Add Enterprise Login** validating `yellowwizardlab.local`. |
| ![ADUC bulk edit on Design users](screenshots/03-dc01-aduc-bulk-edit-design.png) | [`03-dc01-aduc-bulk-edit-design.png`](screenshots/03-dc01-aduc-bulk-edit-design.png) — Bulk edit on the `Organization` tab for all four active `OU=Design` accounts. |
| ![OU=Users delegation ACL](screenshots/04-dc01-ou-users-delegation-acl.png) | [`04-dc01-ou-users-delegation-acl.png`](screenshots/04-dc01-ou-users-delegation-acl.png) — `OU=Users` *Advanced Security Settings* showing explicit delegated ACEs for `sara.neri`. |
| ![AGDLP group nesting](screenshots/05-dc01-agdlp-group-nesting.png) | [`05-dc01-agdlp-group-nesting.png`](screenshots/05-dc01-agdlp-group-nesting.png) — `DL_Share_DesignProjects_Modify` containing `GG_Design_Staff` (`G → DL` nesting). |
| ![SRV01 Effective Access](screenshots/06-srv01-effective-access-design.png) | [`06-srv01-effective-access-design.png`](screenshots/06-srv01-effective-access-design.png) — `SRV01` *Effective Access* confirming **Modify** rights for `marco.rossi` via AGDLP. |
| ![Expanded OU tree](screenshots/07-dc01-ou-tree-complete.png) | [`07-dc01-ou-tree-complete.png`](screenshots/07-dc01-ou-tree-complete.png) — Full `YellowWizardLab_Corp` OU layout (`Standard` / `Kiosk` / `Linux`, `Templates`, `ServiceAccounts`). |

## Notes & Gotchas
* **Why `redircmp` matters:** Pointing default joins to `OU=Standard` ensures new office PCs don't accidentally drop into `OU=Kiosk` and pick up lockdown policies later.
* **Linux AD join without `sssd.conf` edits:** Fedora's GNOME Enterprise Login handles enrollment cleanly once hostname (`client03`), time sync, and the `yellowwizardlab.local` search domain are set—just remember to double-check the reverse DNS `PTR` record afterward.
* **Future-proofing Entra ID sync:** Keeping `ServiceAccounts` and `Templates` in dedicated OUs makes scoping hybrid sync in Lab 6 much simpler.
