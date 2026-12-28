# Lab 5: Multi-Site Expansion (`Florence-HQ` & `Milan-Branch`)

## Overview
Expands `yellowwizardlab.local` to simulate a branch office in **Milan** (`Branch-LAN`, `10.20.20.0/24`) linked to **Florence HQ** (`HQ-LAN`, `10.10.10.0/24`) over a metered WAN. Adds NAT-free routing between both subnets, AD Sites and Subnets, a non-Global Catalog branch DC (`DC03`), tuned intersite replication, and **Universal Group Membership Caching (UGMC)**.

## What Changed
* Attached a second `VirtIO` NIC to **`SRV01`** on `Branch-LAN` (`10.20.20.20/24`, no default gateway, blank DNS, DNS registration disabled) and enabled **Remote Access → Routing** (**LAN routing** only, no NAT) in `rrasmgmt.msc`.
* Added persistent static routes between both subnets so traffic routes directly without NAT:
  ```cmd
  :: On DC01 and DC02
  route -p add 10.20.20.0 mask 255.255.255.0 10.10.10.20

  :: On DC03
  route -p add 10.10.10.0 mask 255.255.255.0 10.20.20.20
  ```
* In `dssite.msc`, renamed `Default-First-Site-Name` to **`Florence-HQ`**, created **`Milan-Branch`**, and mapped `10.10.10.0/24` → `Florence-HQ` and `10.20.20.0/24` → `Milan-Branch`.
* Promoted **`DC03`** (`10.20.20.10/24`) into **`Milan-Branch`** as a **non-GC** DC and DNS server (`NTDS`/`Logs`/`SYSVOL` kept on `C:`), initially pointing DNS to `10.10.10.10`/`10.10.10.11`, then updated post-promo to `10.20.20.10`/`10.10.10.10` with forwarder `8.8.8.8`.
* Created an AD-integrated reverse lookup zone for `Branch-LAN` (**`20.20.10.in-addr.arpa`**, domain-wide replication) with PTR `10.20.20.10` → `dc03.yellowwizardlab.local.`.
* Renamed `DEFAULTIPSITELINK` to **`WAN-Florence-Milan`** (Cost `200`, replicate every `60` minutes) and enabled **UGMC** on `Milan-Branch` refreshing from `Florence-HQ`.

## Configuration

### IP, DNS & Persistent Routing Matrix

| Host | Site / Network | IPv4 / Mask | Gateway | DNS (Preferred / Alternate) | Persistent Static Route | Role Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`DC01`** | `Florence-HQ` (`HQ-LAN`) | `10.10.10.10/24` | `10.10.10.1` | `10.10.10.11` / `10.10.10.10` | `10.20.20.0/24` → `10.10.10.20` | GC, DNS, Infrastructure Master |
| **`DC02`** | `Florence-HQ` (`HQ-LAN`) | `10.10.10.11/24` | `10.10.10.1` | `10.10.10.10` / `10.10.10.11` | `10.20.20.0/24` → `10.10.10.20` | GC, DNS, PDC Emulator, RID Master |
| **`SRV01`** | `HQ-LAN` + `Branch-LAN` | `10.10.10.20/24` (HQ)<br/>`10.20.20.20/24` (Branch) | `10.10.10.1` (HQ)<br/>*(none on Branch)* | `10.10.10.10` / `10.10.10.11` (HQ)<br/>*(blank on Branch, no DHCP, no DNS reg.)* | N/A (directly connected router) | Dual-homed VirtIO, RRAS LAN routing (no NAT) |
| **`DC03`** | `Milan-Branch` (`Branch-LAN`) | `10.20.20.10/24` | `10.20.20.1` | `10.20.20.10` / `10.10.10.10` *(post-promo)* | `10.10.10.0/24` → `10.20.20.20` | Non-GC DC, DNS (forwarder `8.8.8.8`), UGMC |

## Screenshots
*Redundant captures (`virt-manager` dual-NIC wiring and `SYSVOL` browse) were skipped to keep things concise.*

| Preview | Description |
| :--- | :--- |
| ![DC01 persistent static route](screenshots/01-dc01-persistent-static-route.png) | [`01-dc01-persistent-static-route.png`](screenshots/01-dc01-persistent-static-route.png) — `route -p add` (`OK!`) and `route print -4` (*Persistent Routes*) on `DC01`. |
| ![Sites and subnets in dssite.msc](screenshots/02-dc02-dssite-sites-subnets.png) | [`02-dc02-dssite-sites-subnets.png`](screenshots/02-dc02-dssite-sites-subnets.png) — `dssite.msc` showing `Florence-HQ` (`DC01`, `DC02`), `Milan-Branch` (`DC03`), and both subnets. |
| ![DC03 NTDS Settings non-GC](screenshots/03-dc02-dc03-ntds-non-gc.png) | [`03-dc02-dc03-ntds-non-gc.png`](screenshots/03-dc02-dc03-ntds-non-gc.png) — `DC03` → `NTDS Settings` confirming **Global Catalog** is unchecked. |
| ![WAN-Florence-Milan site link](screenshots/04-dc02-wan-florence-milan.png) | [`04-dc02-wan-florence-milan.png`](screenshots/04-dc02-wan-florence-milan.png) — `WAN-Florence-Milan` properties (Cost `200`, replicate every `60` minutes). |
| ![UGMC enabled on Milan-Branch](screenshots/05-dc02-milan-ugmc.png) | [`05-dc02-milan-ugmc.png`](screenshots/05-dc02-milan-ugmc.png) — `Milan-Branch` → `NTDS Site Settings` with **UGMC** pulling from `Florence-HQ`. |
| ![SRV01 RRAS LAN routing](screenshots/06-srv01-rras-lan-routing.png) | [`06-srv01-rras-lan-routing.png`](screenshots/06-srv01-rras-lan-routing.png) — `rrasmgmt.msc` on `SRV01` showing interfaces `Up` and live IPv4 traffic. |
| ![DC03 DNS Monitoring PASS](screenshots/07-dc03-dns-monitoring-pass.png) | [`07-dc03-dns-monitoring-pass.png`](screenshots/07-dc03-dns-monitoring-pass.png) — DNS Monitoring on `DC03` (`PASS` simple & recursive) with both reverse lookup zones listed. |

## Notes & Gotchas
* **Replication lag on `DomainDnsZones`:** With `WAN-Florence-Milan` set to 60 minutes, the new `20.20.10.in-addr.arpa` zone didn't show up right away on `DC02` (even though `dc03`'s `A` record was already there from promotion). Forced sync with `repadmin /replicate DC02 DC03 DC=DomainDnsZones,DC=yellowwizardlab,DC=local` and restarted the DNS Server service on `DC02` to bring it online.
* **`DC03` storage shortcut:** Keeping `NTDS`, `Logs`, and `SYSVOL` on `C:` keeps this lab simple since isolated storage was already done on `DC02` in Lab 3. In production, standardize on separate data volumes across all DCs so a full `C:` drive can't take AD down.
