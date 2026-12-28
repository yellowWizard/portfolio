# Lab 4: Central Store, Password Policies, gMSA & Hardened GPOs

## Overview
Hardens `yellowwizardlab.local` by moving ADMX templates into a replicated Central Store, tightening domain and privileged-account password policies, replacing the old static-password `svc_backup` account with a **gMSA (`gmsa_backup$`)**, and rolling out **OU-targeted GPOs** (no WMI filters) tailored to `Standard`, `Kiosk`, and `Linux` clients.

## What Changed
* Created the **Group Policy Central Store** in `SYSVOL` (`\\yellowwizardlab.local\SYSVOL\yellowwizardlab.local\Policies\PolicyDefinitions`) by copying `.admx` files and language subfolder(s) (`en-US` / `it-IT`) from `C:\Windows\PolicyDefinitions` (DFS-R replicated across `DC01` and `DC02`, verified in `gpmc.msc`).
* Tightened the **Default Domain Password Policy** (min length `12`, max age `90` days, history `24`, complexity and default min age kept; lockout `5` attempts, `15` min duration/reset).
* Added a Fine-Grained Password Policy (**`PSO_Privileged_Accounts`**, precedence `10`) via `dsac.exe` for `Domain Admins` and `GG_IT_Helpdesk` (min length `16`, history `24`, max age `90` days, complexity enabled, lockout `3` attempts, `15` min duration/reset). Verified resultant settings on `sara.neri`.
* Created the KDS Root Key (`-10h` lab offset) and **`gmsa_backup$`** in `OU=ServiceAccounts` restricted strictly to `SRV01$`, installed the missing RSAT **Active Directory module for Windows PowerShell** on `SRV01`, validated the gMSA, and removed `svc_backup` from `Administrators` before disabling it.

  ```powershell
  # On DC02 (Administrator)
  Add-KdsRootKey -EffectiveTime (Get-Date).AddHours(-10)
  Get-KdsRootKey
  # Output redacted: KeyId : <REDACTED_GUID>, EffectiveTime : <DATE_MINUS_10H>

  New-ADServiceAccount -Name "gmsa_backup" `
    -DNSHostName "gmsa_backup.yellowwizardlab.local" `
    -Path "OU=ServiceAccounts,OU=Users,OU=YellowWizardLab_Corp,DC=yellowwizardlab,DC=local" `
    -PrincipalsAllowedToRetrieveManagedPassword "SRV01$"

  Get-ADServiceAccount -Identity "gmsa_backup" -Properties PrincipalsAllowedToRetrieveManagedPassword,DistinguishedName
  # Output: SamAccountName gmsa_backup$, allowed exclusively on SRV01$ (ObjectGUID/SID redacted if pasted raw)

  # On SRV01 (Administrator, after enabling RSAT AD PowerShell module)
  Install-ADServiceAccount -Identity "gmsa_backup"
  Test-ADServiceAccount -Identity "gmsa_backup"
  # Output: True
  ```

* Deployed three OU-targeted GPOs with **zero WMI filters**, backed up all four modified/new GPOs (including `Default Domain Policy`) to `C:\GPO_Backups`, and exported HTML reports to `configs/`.

## Configuration

### Security & GPO Summary

| Component | Location / Scope | Key Settings |
| :--- | :--- | :--- |
| **Central Store** | `SYSVOL\yellowwizardlab.local\Policies\PolicyDefinitions` | `.admx` templates + matching language folders (`en-US` / `it-IT`), DFS-R replicated across `DC01`/`DC02`. |
| **Default Domain Policy** | Domain root | Min length `12`, Max age `90` days, History `24`, Lockout `5` attempts (`15` min duration/reset). |
| **`PSO_Privileged_Accounts`** | `System\Password Settings Container` | Precedence `10`, Min length `16`, History `24`, Max age `90` days, Lockout `3` attempts (`15` min). Applies to `Domain Admins`, `GG_IT_Helpdesk`. |
| **KDS Root Key & gMSA** | `OU=ServiceAccounts,OU=Users,OU=YellowWizardLab_Corp` | KDS `-10h` offset; `gmsa_backup$` authorized exclusively for `SRV01$`. |
| **Legacy `svc_backup`** | `OU=ServiceAccounts` | Removed from `Administrators` and disabled. |
| **`GPO_Workstations_Baseline`** | Linked to `OU=Standard` and `OU=Kiosk` (`OU=Linux` unlinked) | Deny all Removable Storage classes; always digitally sign SMB client communications. |
| **`GPO_Sales_Lockdown`** | Linked to `OU=Users,OU=YellowWizardLab_Corp` | Prohibits Control Panel & PC settings. Security Filtering: `GG_Sales_Staff` (`Authenticated Users` set to `Read`-only per MS16-072; default system entries kept). |
| **`GPO_Kiosk_Loopback`** | Linked only to `OU=Kiosk` (Link Order `1`) | Loopback `Replace`; removes Run (`Win+R`), blocks `cmd.exe` (keeps script processing = `No`), removes Task Manager. |

### Workstation & GPO Targeting Matrix

| Endpoint / OU | Linked GPOs | User GPOs Evaluated | WMI Filters |
| :--- | :--- | :--- | :--- |
| **`CLIENT01`** (`OU=Standard`) | `GPO_Workstations_Baseline` | `GPO_Sales_Lockdown` (only for `GG_Sales_Staff`) | None |
| **`CLIENT02`** (`OU=Kiosk`) | `GPO_Kiosk_Loopback` (`1`), `GPO_Workstations_Baseline` (`2`) | Loopback `Replace` applies `GPO_Kiosk_Loopback` to **all** signing-in users | None |
| **`CLIENT03`** (`OU=Linux`) | *None* | *None* (Linux client isolated from Windows GPOs) | None |

## Screenshots

| Preview | Description |
| :--- | :--- |
| ![Central Store verified](screenshots/01-dc02-central-store-verified.png) | [`01-dc02-central-store-verified.png`](screenshots/01-dc02-central-store-verified.png) — `SYSVOL\...\Policies\PolicyDefinitions` alongside GPMC Editor confirming Central Store retrieval. |
| ![Default Domain Password Policy](screenshots/02-dc02-default-domain-password-policy.png) | [`02-dc02-default-domain-password-policy.png`](screenshots/02-dc02-default-domain-password-policy.png) — `Default Domain Policy` *Settings* tab showing the updated password and lockout values. |
| ![PSO Privileged Accounts](screenshots/03-dc02-pso-privileged-accounts.png) | [`03-dc02-pso-privileged-accounts.png`](screenshots/03-dc02-pso-privileged-accounts.png) — `PSO_Privileged_Accounts` in ADAC (thresholds, precedence `10`, and *Directly Applies To*). |
| ![KDS and gMSA created](screenshots/04-dc02-kds-gmsa-created.png) | [`04-dc02-kds-gmsa-created.png`](screenshots/04-dc02-kds-gmsa-created.png) — PowerShell check on `DC02` for `Get-KdsRootKey` and `Get-ADServiceAccount` (`gmsa_backup$`). |
| ![ServiceAccounts OU](screenshots/05-dc02-service-accounts-ou.png) | [`05-dc02-service-accounts-ou.png`](screenshots/05-dc02-service-accounts-ou.png) — `OU=ServiceAccounts` showing `svc_backup` disabled and `gmsa_backup$` ready. |
| ![GPMC OU Links](screenshots/06-dc02-gpmc-ou-links.png) | [`06-dc02-gpmc-ou-links.png`](screenshots/06-dc02-gpmc-ou-links.png) — GPMC tree showing links on `Users`, `Standard`, and `Kiosk` (Link Order `1`), with `Linux` unlinked. |
| ![GPO Sales Delegation](screenshots/07-dc02-gpo-sales-delegation.png) | [`07-dc02-gpo-sales-delegation.png`](screenshots/07-dc02-gpo-sales-delegation.png) — `GPO_Sales_Lockdown` *Delegation* tab proving `GG_Sales_Staff` filtering + MS16-072 `Read` permission. |

**Config Exports (`configs/`)**
* [`Default_Domain_Policy.html`](configs/Default_Domain_Policy.html) — Hardened password and lockout policy at domain root.
* [`GPO_Workstations_Baseline.html`](configs/GPO_Workstations_Baseline.html) — Removable storage block and mandatory SMB client signing (`OU=Standard`, `OU=Kiosk`).
* [`GPO_Sales_Lockdown.html`](configs/GPO_Sales_Lockdown.html) — Control Panel & PC settings restriction filtered to `GG_Sales_Staff` (MS16-072 `Read` delegation).
* [`GPO_Kiosk_Loopback.html`](configs/GPO_Kiosk_Loopback.html) — Loopback `Replace` mode disabling Run (`Win+R`), `cmd.exe`, and Task Manager (`OU=Kiosk`, Link Order `1`).

## Notes & Gotchas
* **`OU=Users` + Security Filtering vs. `OU=Sales`:** If a GPO maps 1:1 to a single department, linking directly to `OU=Sales` is cleaner in production. Linking `GPO_Sales_Lockdown` to `OU=Users` makes sense when members live across sub-OUs—and it lets us test the required **MS16-072** delegation fix (`Authenticated Users: Read` only, *Apply group policy* unchecked, so computer accounts can fetch the policy without applying it).
* **`cmd.exe` block isn't enough on its own:** Keeping script processing set to `No` keeps `.bat`/`.cmd` logon scripts working, while blocking `cmd.exe` does **not** block `powershell.exe` or Windows Terminal. In production, pair it with **AppLocker**, **App Control for Business (WDAC)**, or **Assigned Access / Shell Launcher**.
* **Loopback `Replace` hits admins too:** Because `GPO_Kiosk_Loopback` uses **Replace** mode, local/domain admins logging into `CLIENT02` get locked down as well. For recovery, move the computer object out of `OU=Kiosk` from `DC02` and refresh policy.
* **Missing RSAT module on `SRV01`:** `Install-ADServiceAccount` and `Test-ADServiceAccount` failed at first because the *Active Directory module for Windows PowerShell* isn't installed by default on member servers. Enabling it under *Remote Server Administration Tools → AD DS and AD LDS Tools* fixes it without adding full AD DS roles.
