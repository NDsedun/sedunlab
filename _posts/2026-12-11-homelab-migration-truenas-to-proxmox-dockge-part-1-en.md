---
title: "The Great Homelab Migration (Part 1): Moving 15+ Services from TrueNAS SCALE to an HP EliteDesk 800 G4 with Proxmox VE 9, Dockge & WUD"
date: 2026-12-11 14:35:00 +0200
categories: [homelab, devops]
tags: [proxmox, truenas, docker, dockge, wud, homelab, migration, minipc, self-hosted, virtualization]
image:
  path: /assets/img/posts/homelab-migration-part1-cover.jpg
  alt: Real-world Homelab Migration - Moving 15+ Docker services from TrueNAS SCALE to an HP EliteDesk 800 G4 running Proxmox VE 9
lang: en
hidden: true
alt_lang_url: /posts/homelab-migration-truenas-to-proxmox-dockge-part-1/
---

[🇺🇦 Читати цю статтю українською мовою](/posts/homelab-migration-truenas-to-proxmox-dockge-part-1/)

---

Not long ago, in our [homelab architectural audit](/posts/homelab-separation-truenas-proxmox-minipc-guide-en/), decoupling compute workloads from TrueNAS was still a blueprint tested inside Hyper-V. The planning phase is officially over — **the migration is live in production!**

A 1-liter corporate **HP EliteDesk 800 G4** mini-PC (`Intel Core i5-8500`, 6 cores, UHD Graphics 630) now sits on the desk running **Proxmox VE 9**, and all 15+ services, media libraries, and Docker stacks have been cleanly migrated off TrueNAS into a dedicated two-tier architecture.

Because this real-world migration surfaced so many practical details and battle-tested gotchas, we split the write-up into a **two-part field report**:
* **Part 1 (this article):** clean network & IP planning, BIOS + Wake-on-LAN setup, Proxmox VE 9 foundation, adopting **Dockge + WUD** over Portainer, and the full map of all 15+ migrated services.
* **[Part 2 (next)](/posts/proxmox-truenas-nfs-blackout-recovery-troubleshooting-part-2-en/):** solving the post-blackout Proxmox vs. TrueNAS NFS boot race condition with `systemd` self-healing daemons, plus a cheat sheet of **9 real-world migration gotchas** we hit and fixed.

---

## 1. Final Network Topology & The Golden Rule of DHCP

Before spinning up your very first VM in Proxmox, get your LAN IP plan straight. Our #1 hard-earned rule: **shrink your router's DHCP pool!**

On the home router (`LAN → DHCP Server`), we capped dynamic leases at **`192.168.50.2 – 192.168.50.199`** and reserved **`.200 – .254`** exclusively for static servers, VMs, and LXC containers. Skip this step, and a random phone or smart bulb will eventually hijack your DNS server's static IP — leaving the entire house staring at `connection refused` on port `53`.

![Homelab Migration Network Topology: Proxmox VE 9 on HP EliteDesk 800 G4 + TrueNAS SCALE](/assets/img/posts/homelab-migration-network-topology-map.jpg)
_Fig. 1. Production topology after migration: router, HP EliteDesk Proxmox VE 9 running LXC/VM tiers, and TrueNAS SCALE as pure ZFS storage_

### Static Node & IP Allocation Table

| Node / Service | Type | Static IP | Primary Port / UI | Role |
| :--- | :--- | :--- | :--- | :--- |
| **Home Router** | Gateway | `192.168.50.1` | `:8443` (HTTPS) | Gateway, DHCP (`.2–.199`), Primary DNS → `.221` |
| **TrueNAS SCALE** | Bare-metal | `192.168.50.67` | `:4434` (HTTPS), `:9100` | Pure ZFS storage (`storage`), NFSv4, `transmission` + `node-exporter` |
| **`pve` (HP 800 G4)** | Proxmox VE 9 | `192.168.50.220` | `:8006` (HTTPS), `:9100` | Hypervisor (`i5-8500`, 6 cores, 8 GB RAM, 256 GB SSD) |
| **`adguard` (`CT 100`)** | Proxmox LXC | `192.168.50.221` | `:80` (UI), `:53` (DNS) | Local DNS (`*.home.example.com`) & ad blocking |
| **`ubuntu-docker` (`VM 101`)** | Proxmox VM | `192.168.50.222` | `:5001` (Dockge) | Ubuntu 24.04 LTS (4 vCPU, 4 GB RAM, 80 GB) — all Docker stacks |
| **`jellyfin` (`CT 102`)** | Proxmox LXC | `192.168.50.223` | `:8096` | Media server with hardware Intel QuickSync (`UHD 630`) |
| **`plex` (`CT 103`)** | Proxmox LXC | `192.168.50.224` | `:32400/web` | Secondary test LXC (trivially removable once retired) |

---

## 2. Hardware, BIOS & Bulletproof Wake-on-LAN

### HP EliteDesk 800 G4 (`192.168.50.220`)
The mini-PC arrived with a 6-core `Intel Core i5-8500`, `8 GB DDR4` (one free SO-DIMM slot ready for an easy `16 GB` upgrade), and a `256 GB` SSD (plus an open second M.2 NVMe bay).

Essential HP BIOS (`F10`) tweaks applied on day one:
* **`Advanced → Secure Boot Configuration`:** Secure Boot → **Disabled** (required for Proxmox).
* **`Advanced → System Options`:** `VTx` → **Enabled**, `VT-d` → **Enabled** (hardware KVM acceleration).
* **`Advanced → Boot Options`:** `After Power Loss` → **`Power On`** (automatic boot once grid power returns).
* **`Advanced → Power Management Options`:** `S5 Maximum Power Savings` → **Unchecked** (otherwise Wake-on-LAN won't work!), while `Runtime` and `Extended Idle` power savings stay **Checked**.
* **`Advanced → Built-In Device Options`:** `Wake On LAN` → **`Boot to Hard Drive`**.

### TrueNAS SCALE (`192.168.50.67`) — Making Wake-on-LAN Stick
On the legacy `ASUS P8B75-V` board (`i5-3550`, 24 GB DDR3), we set two BIOS options under `Advanced → APM`:
* **`ErP Ready`** → **Disabled** *(ErP cuts standby power to the NIC and kills WoL!)*
* **`Power On By PCI-E/PCI`** → **Enabled**.

Inside TrueNAS SCALE itself, the `enp3s0` interface can drop its WoL flag across reboots. To persist it permanently, we added an init script under **`System → Advanced Settings → Init/Shutdown Scripts`**:
* **Type:** `Command` | **When:** `Post Init` | **Command:** `ethtool -s enp3s0 wol g`

Verify via TrueNAS shell:
```bash
sudo ethtool enp3s0 | grep -i wake
# Expected output: Wake-on: g
```

---

## 3. Proxmox VE 9 Core Setup

Right after installing Proxmox VE 9, we completed four clean baseline steps:

1. **Community Repositories:** Under `pve → Updates → Repositories`, disabled `pve-enterprise` and `ceph` enterprise, then added **`No-Subscription`**.
2. **Host Hardware Telemetry for Grafana:** Installed `prometheus-node-exporter` (port `9100`) directly on the Proxmox host:
   ```bash
   apt update && apt install -y prometheus-node-exporter
   systemctl enable --now prometheus-node-exporter
   ```
3. **Storage Layout (`Datacenter → Storage`):**
   * `local` (~64 GB) — Proxmox OS, ISOs, and templates *(removed `Backup` content type so local disk never fills up with backups!)*.
   * `local-lvm` (~141 GB, LVM-Thin) — all VM and LXC root disks.
   * `proxmox_backups` (NFS `192.168.50.67:/mnt/storage/proxmox-backups`) — automated weekly backups (`Snapshot`, `ZSTD`, `Keep Last: 3`).
4. **Boot Order (`Options → Start/Shutdown order`):**
   * **`CT 100 (adguard)`:** `Start at boot: Yes`, `Order: 1`, `Startup delay: 5s` (DNS comes up first!).
   * **`VM 101 (ubuntu-docker)`:** `Start at boot: Yes`, `Order: 2`.
   * **`CT 102 (jellyfin)` / `CT 103 (plex)`:** `Start at boot: No` (`pct set 102 -onboot 0`) — we hand boot control to a smart `systemd` watcher that waits for TrueNAS NFS (covered in full in [Part 2](/posts/proxmox-truenas-nfs-blackout-recovery-troubleshooting-part-2-en/)!).

---

## 4. Dockge + WUD: Clean Management for 15+ Docker Containers

Instead of bulky Portainer (which hides compose files inside its internal database), we deployed **Dockge** (by the creator of *Uptime Kuma*) inside `ubuntu-docker` (`192.168.50.222`).

Every stack lives cleanly on disk inside **`/opt/stacks/`**, while Dockge (`:5001`) provides a crisp web UI, live logs, YAML editing, and one-click `Update` buttons.

Here is the full inventory of all 11 stacks (15+ containers) migrated to `ubuntu-docker`:

| Stack (`/opt/stacks/...`) | Container(s) | Port | Migration Notes |
| :--- | :--- | :--- | :--- |
| **`gateway`** | `nginx-proxy-manager` | `80`, `81`, `443` | Reverse proxy + SSL for `*.home.example.com` |
| **`monitoring`** | `grafana`, `prometheus`, `node-exporter`, `docker-proxy` | `3000`, `9090`, `2375` | Prometheus scrapes `ubuntu-docker`, `pve` (`.220:9100`), `truenas` (`.67:9100`), and external VPS |
| **`couchdb`** | `couchdb` | `5984` | Obsidian note sync (`notes.home.example.com`) |
| **`tuya-dashboard`** | `tuya-dashboard` | `3080` (`host`) | Smart home telemetry panel (built from source with `--build`) |
| **`homepage`** | `homepage` | `30054` | Unified dashboard mounted directly to `/var/run/docker.sock:ro` |
| **`uptime-kuma`** | `uptime-kuma` (`v2`) | `3001` | Upgraded to v2 + status page `homelab` for Homepage widget |
| **`audiobookshelf`** | `audiobookshelf` | `30067` | Metadata & DB on fast SSD; audio library over NFS `/mnt/truenas/media/Abooks` |
| **`kavita`** | `kavita` | `30069` | E-book library over NFS `/mnt/truenas/media/Books` |
| **`photoprism`** | `photoprism` | `2342` | Originals pulled out of `.ix-apps` into a clean `/mnt/storage/Media/Photos` dataset |
| **`navidrome`** | `navidrome` | `4533` | Featherweight OpenSubsonic music server (paired with **Symfonium** on Android!) |
| **`wud`** | `wud` (`getwud/wud:latest`) | `3005` | **What's Up Docker** — checks daily at 09:00 for fresh Docker image updates! |

### Day-to-Day Maintenance Workflow
1. Open **WUD (`:3005`)** to see which containers have upstream updates available (and optionally enable `WUD_TRIGGER_TELEGRAM_*` for push alerts).
2. Open **Dockge (`:5001`)**:
   * For `:latest` minor updates → select stack → click **`Update`**.
   * For major version jumps (like `uptime-kuma:1 → :2`) → take a 2-second **Snapshot** on `VM 101` in Proxmox first, then bump the tag in Dockge!
3. LXC containers (`AdGuard`, `Jellyfin`, `Plex`) deployed via *Proxmox VE Helper-Scripts* update with a single `update` command inside the container shell.

---

## 5. LXC Media Servers & Local DNS

* **AdGuard Home (`CT 100`, `.221`):** Restored our existing `AdGuardHome.yaml` into `/opt/AdGuardHome/` and configured wildcard DNS rewrite `*.home.example.com → 192.168.50.222` (Nginx Proxy Manager).
* **Jellyfin (`CT 102`, `.223`) & Plex (`CT 103`, `.224`):** Both LXC containers share hardware **Intel QuickSync (`UHD 630`, `/dev/dri/renderD128`)** and mount TrueNAS media through Proxmox host bind mounts:
  ```bash
  pct set 102 -mp0 /mnt/truenas-media/Video,mp=/mnt/Video
  pct set 102 -mp1 /mnt/truenas-media/Music,mp=/mnt/Audio
  ```
  *(Bind-mounted media folders are automatically excluded from Proxmox snapshots, keeping nightly Jellyfin backups tiny and fast!)*

---

## What's Next?

Part 1 established the clean foundation: static IP hygiene, BIOS & Wake-on-LAN, Proxmox VE 9, Dockge + WUD, and 15+ migrated containers.

The real stress test began when we **pulled the plug to simulate a blackout** — exposing an ugly boot race condition between a 25-second HP Mini-PC and a 3-minute TrueNAS NFS pool, alongside nine sneaky real-world migration gotchas (`.ppstorage` breaking PhotoPrism, WUD 9 auth crashes, ZFS child datasets, and Homepage widget traps).

👉 **Continue straight to Part 2:** [Solving the Post-Blackout Proxmox + TrueNAS NFS Boot Race Condition & 9 Real-World Migration Gotchas](/posts/proxmox-truenas-nfs-blackout-recovery-troubleshooting-part-2-en/)!
