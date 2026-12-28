# Lab 6: Hybrid Cloud Identity (Microsoft Entra Connect Sync & Seamless SSO)

## Overview
Extends `yellowwizardlab.local` to **Microsoft Entra ID Free** using **Microsoft Entra Connect Sync** (*Customize* mode). Active employees can sign in to the cloud with their AD credentials through **PHS** and **Seamless SSO** (configured both tenant/server-side and client-side via a GPO on `OU=Standard`), while service accounts, disabled templates, and computer objects stay strictly on-premises.

## What Changed
* Prepped the **Entra ID Free** tenant (`entra.microsoft.com`): checked for disabled/suspended warnings, noted the primary `.onmicrosoft.com` domain, and created the cloud-only **`syncadmin`** account with **Hybrid Identity Administrator** (*least privilege*), password activated, and MFA/Security Defaults enabled.
* Added `<YOUR_TENANT>.onmicrosoft.com` as an **Alternative UPN Suffix** in `domain.msc` on `DC02` and updated the UPN suffix on all six active employees (`marco.rossi`, `elena.bianchi`, `giulia.conti`, `andrea.moretti`, `luca.verdi`, `sara.neri`) in `dsa.msc`, leaving Pre-Windows 2000 logon names untouched. Confirmed `_Template_Design`, `svc_backup`, and `gmsa_backup$` stayed outside synced OUs.
* Deployed **Microsoft Entra Connect Sync** (latest supported build from `entra.microsoft.com`) in *Customize* mode on **`SRV01`** using the default SQL Server Express LocalDB and groups, with **Password Hash Synchronization (PHS)**, **Seamless SSO** (creating `AZUREADSSOACC`), an auto-generated least-privilege **`MSOL_...`** AD account, `mS-DS-ConsistencyGuid` as *sourceAnchor*, and **OU Filtering** scoped strictly to `Design`, `Sales`, `IT`, and `Groups`. (Microsoft 365 licensing was skipped since this is an Entra ID Free tenant.)
* Created **`GPO_Seamless_SSO`** on `DC02` (`gpmc.msc`, no WMI filters), linked it exclusively to `YellowWizardLab_Corp\Computers\Workstations\Standard`, verified silent sign-in on `CLIENT01`, and exported the GPO report to `configs/GPO_Seamless_SSO.html`.

## Configuration

### Component & Scope Matrix

| Component | Role in Lab 6 | Details / Scope |
| :--- | :--- | :--- |
| **`DC01`** (`10.10.10.10`) | Primary DNS & FSMO | Infrastructure, Domain Naming, and Schema Master |
| **`DC02`** (`10.10.10.11`) | Secondary DNS & PDC/RID | Alternative UPN Suffix (`domain.msc`), employee UPN updates (`dsa.msc`), and **`GPO_Seamless_SSO`** (`gpmc.msc`) |
| **`SRV01`** (`10.10.10.20` HQ / `10.20.20.20` Branch, no GW/DNS) | Synchronization host | **Microsoft Entra Connect Sync** (LocalDB, PHS, server-side Seamless SSO, `MSOL_...` account) |
| **`CLIENT01`** (`10.10.10.100`, `OU=Standard`) | Verification client | End-to-end browser sign-in tests (PHS and silent Seamless SSO in Microsoft Edge) |
| **`syncadmin`** (cloud-only) | Connector admin | **Hybrid Identity Administrator** role (*least privilege*) |
| **Synced OUs** (`YellowWizardLab_Corp`) | In scope | `Users\Design`, `Users\Sales`, `Users\IT`, `Groups` (`RoleGroups` and `ResourceGroups`) |
| **Excluded OUs** | On-premises only | `Users\Templates` (`_Template_Design`), `Users\ServiceAccounts` (`svc_backup`, `gmsa_backup$`), `Computers`, default containers |

### `GPO_Seamless_SSO` Settings (`OU=Standard`)
Configured under `Computer Configuration → Policies → Administrative Templates → Windows Components → Internet Explorer → Internet Control Panel → Security Page`:

| Setting | Value |
| :--- | :--- |
| **Site to Zone Assignment List** | `https://autologon.microsoftazuread-sso.com` = **`1`** (*Local Intranet Zone*) |
| **Intranet Zone → Allow updates to status bar via script** | **Enabled** |
| **Intranet Zone → Logon options** | **Automatic logon only in Intranet zone** |

## Screenshots

| Preview | Description |
| :--- | :--- |
| ![syncadmin Hybrid Identity Administrator role](screenshots/01-entra-syncadmin-role.png) | [`01-entra-syncadmin-role.png`](screenshots/01-entra-syncadmin-role.png) — Cloud-only `syncadmin` assigned **Hybrid Identity Administrator** (*least privilege*) in Entra ID. *(Redacted: real tenant domain, Tenant/Object IDs, email/phone, MFA prompts.)* |
| ![Alternative UPN suffix and ADUC user properties](screenshots/02-dc02-upn-suffix-and-aduc.png) | [`02-dc02-upn-suffix-and-aduc.png`](screenshots/02-dc02-upn-suffix-and-aduc.png) — Alternative UPN suffix added in `domain.msc` and updated UPN for `marco.rossi` in `dsa.msc` (`YELLOWWIZARDLAB\marco.rossi` kept intact). *(Redacted: real `.onmicrosoft.com` domain.)* |
| ![Entra Connect Sync User sign-in PHS and Seamless SSO](screenshots/03-srv01-entra-connect-phs-sso.png) | [`03-srv01-entra-connect-phs-sso.png`](screenshots/03-srv01-entra-connect-phs-sso.png) — Entra Connect Sync *User sign-in* page with **PHS** and **Enable single sign-on** selected. *(No redaction.)* |
| ![Entra Connect Sync OU filtering tree](screenshots/04-srv01-entra-connect-ou-filtering.png) | [`04-srv01-entra-connect-ou-filtering.png`](screenshots/04-srv01-entra-connect-ou-filtering.png) — *Domain and OU filtering* scoped exclusively to `Design`, `Sales`, `IT`, and `Groups` (`ServiceAccounts`, `Templates`, and `Computers` excluded). *(Redacted: checked background for real domains.)* |
| ![miisclient green success operations](screenshots/05-srv01-miisclient-success.png) | [`05-srv01-miisclient-success.png`](screenshots/05-srv01-miisclient-success.png) — Synchronization Service Manager (`miisclient.exe`) showing green `success` runs for *Import*, *Synchronization*, and *Export*. *(Redacted: cloud connector `.onmicrosoft.com` name.)* |
| ![Synced users in Microsoft Entra ID](screenshots/06-entra-synced-users-attrs.png) | [`06-entra-synced-users-attrs.png`](screenshots/06-entra-synced-users-attrs.png) — All six synced employees (`On-premises sync enabled = Yes`), with `Company = YellowWizardLab` reflected on the four Design users. *(Redacted: real domain, Tenant/Object IDs; Global Admin account removed.)* |
| ![Synced security groups in Microsoft Entra ID](screenshots/07-entra-synced-groups.png) | [`07-entra-synced-groups.png`](screenshots/07-entra-synced-groups.png) — Synced `GG_*` and `DL_*` security groups (`GG_Design_Staff`, `GG_Sales_Staff`, `GG_IT_Helpdesk`, `DL_Share_DesignProjects_Modify`, `DL_Share_SalesContracts_Modify`). *(Redacted: real domain, Object IDs/GUIDs.)* |
| ![CLIENT01 login on myaccount.microsoft.com](screenshots/08-client01-myaccount-login.png) | [`08-client01-myaccount-login.png`](screenshots/08-client01-myaccount-login.png) — Authenticated `marco.rossi` session on `myaccount.microsoft.com` validating PHS and aligned UPN sign-in. *(Redacted: real domain, personal email, phone, MFA prompts.)* |
| ![GPO_Seamless_SSO linked to OU=Standard](screenshots/09-dc02-gpo-seamless-sso.png) | [`09-dc02-gpo-seamless-sso.png`](screenshots/09-dc02-gpo-seamless-sso.png) — `GPO_Seamless_SSO` linked exclusively to `OU=Standard` (*Computer Configuration*) with `https://autologon.microsoftazuread-sso.com` = `1` and Intranet Zone settings. *(No redaction — `yellowwizardlab.local` is safe to show.)* |
| ![Local intranet zone in inetcpl.cpl on CLIENT01](screenshots/10-client01-inetcpl-sso-zone.png) | [`10-client01-inetcpl-sso-zone.png`](screenshots/10-client01-inetcpl-sso-zone.png) — `https://autologon.microsoftazuread-sso.com` applied via GPO in `inetcpl.cpl` (*Local intranet → Sites → Advanced*) on `CLIENT01`. *(Redacted: checked background for real domains.)* |

**Config Exports (`configs/`)**
* [`GPO_Seamless_SSO.html`](configs/GPO_Seamless_SSO.html) — Sanitized HTML GPO report exported from `gpmc.msc` on `DC02` (checked for real domains/emails; redacting the local GPO `Unique ID` is optional).

## Notes & Gotchas

* **Inconsistent `Company` attribute:** Only the four `Design` users show `Company = YellowWizardLab` (alongside `Department` and `City`) from the Lab 2 bulk edit—proof that AD attributes sync as-is. In production, standardize those fields across every department during onboarding.
* **Lab teardown:** All lab VMs, the sync connector, and test Entra objects are scheduled for full cleanup right after publishing this portfolio, which is why no separate *Block sign-in* screenshot was captured after validating `marco.rossi`.