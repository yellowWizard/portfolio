# Active Directory & Hybrid Identity Lab Series

## Overview
**YellowWizardLab** is a hands-on homelab built on Linux KVM (`libvirt` / `virt-manager`) that simulates the IT evolution of a small creative studio in Florence growing into a multi-site, hybrid-cloud environment. 

Over seven progressive labs, the setup goes from a handful of blank VMs to a redundant, multi-site **Active Directory** infrastructure (`yellowwizardlab.local`) supporting segmented Windows and Linux endpoints, hardened GPOs, and hybrid identity sync with **Microsoft Entra ID Free**.

## Lab Roadmap & Navigation

| Lab | Title | What It Covers |
| :--- | :--- | :--- |
| **[Lab 0](./Lab-00-Virtual-Infrastructure/)** | Virtual Infrastructure & Network Foundation | Two isolated NAT networks (`HQ-LAN` and `Branch-LAN`) and seven baseline VirtIO VMs. |
| **[Lab 1](./Lab-01-Forest-Root-DNS/)** | Forest Root (`DC01`), DNS & Member Joins | Initial AD domain (`yellowwizardlab.local`), forward/reverse DNS, `SRV01` file server, and first client join. |
| **[Lab 2](./Lab-02-OU-AGDLP-Delegation-Linux/)** | OU Structure, Linux Join, Delegation & AGDLP | `YellowWizardLab_Corp` OU tree, `redircmp`, Fedora AD join, Helpdesk delegation, and AGDLP share permissions. |
| **[Lab 3](./Lab-03-Replica-DC-DNS-FSMO/)** | Replica DC (`DC02`), Isolated Storage & FSMO | Redundant DC/DNS with AD DS files split off `C:`, cross-registered DNS, and FSMO role rebalancing. |
| **[Lab 4](./Lab-04-GPO-FGPP-GMSA-Kiosk/)** | Central Store, Password Policies, gMSA & GPOs | SYSVOL Central Store, `PSO_Privileged_Accounts`, `gmsa_backup$`, and OU-targeted GPOs (`Standard` vs. `Kiosk`). |
| **[Lab 5](./Lab-05-Multisite-Expansion/)** | Multi-Site Expansion (`Florence-HQ` & `Milan-Branch`) | NAT-free RRAS routing, static routes, AD Sites/Subnets, non-GC branch DC (`DC03`), and UGMC. |
| **[Lab 6](./Lab-06-Hybrid-Identity/)** | Hybrid Cloud Identity (Entra Connect & Seamless SSO) | UPN alignment, PHS sync scoped by OU, least-privilege `syncadmin`, and Seamless SSO GPO on `OU=Standard`. |

## Architecture at a Glance

```text
Florence-HQ (HQ-LAN: 10.10.10.0/24)
├── DC01      (10.10.10.10)   — Forest Root DC, DNS, GC, Infra / Domain Naming / Schema Master
├── DC02      (10.10.10.11)   — Replica DC, DNS, GC, PDC / RID Master (isolated NTDS/SYSVOL disks)
├── SRV01     (10.10.10.20)   — File Server, RRAS LAN Router (HQ ↔ Branch), Entra Connect Sync
├── CLIENT01  (10.10.10.100)  — Windows 11 Pro (Standard workstation, Seamless SSO)
├── CLIENT02  (10.10.10.101)  — Windows 11 Pro (Kiosk terminal, Loopback Replace)
└── CLIENT03  (10.10.10.102)  — Fedora Workstation (Linux AD join via Enterprise Login)

Milan-Branch (Branch-LAN: 10.20.20.0/24)
└── DC03      (10.20.20.10)   — Non-GC Branch DC, DNS, UGMC

Cloud (Microsoft Entra ID Free)
└── Tenant    — Synced active users (Design, Sales, IT) + GG_*/DL_* groups via PHS & Seamless SSO
```

## Key Design Choices
* **No WMI Filters:** Every GPO targets specific OUs (plus Security Filtering with MS16-072 `Read` delegation where needed) to keep evaluation fast and easy to audit.
* **Clean Hybrid Scoping:** `ServiceAccounts`, `Templates`, and `Computers` are isolated from active user OUs so Entra ID sync only pushes what actually belongs in the cloud.
* **Least Privilege Everywhere:** Dedicated Helpdesk delegation (`sara.neri`), gMSA instead of static-password service accounts (`svc_backup`), and a cloud-only `Hybrid Identity Administrator` (`syncadmin`) for Entra Connect.
* **Sanitized Documentation:** Sensitive values (real `.onmicrosoft.com` tenant domains, GUIDs, SIDs, emails, and MFA prompts) are redacted across screenshots and exported GPO HTML reports.

## How to Browse
Each lab folder follows the same layout for quick reading:
* **`README.md`** — `Overview`, `What Changed`, `Configuration`, `Screenshots`, and `Notes & Gotchas`.
* **`screenshots/`** — Proof-of-work captures referenced in each README.
* **`configs/`** — Exported HTML GPO reports (Labs 4 and 6).
