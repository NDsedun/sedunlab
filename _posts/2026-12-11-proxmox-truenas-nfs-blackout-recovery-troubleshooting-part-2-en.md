---
title: "The Great Homelab Migration (Part 2): Fixing the Post-Blackout Proxmox + TrueNAS NFS Boot Race Condition & 9 Real-World Gotchas"
date: 2026-12-11 15:05:00 +0200
categories: [homelab, devops]
tags: [proxmox, truenas, nfs, systemd, docker, zfs, homelab, troubleshooting, blackout, linux]
image:
  path: /assets/img/posts/homelab-nfs-recovery-part2-cover.jpg
  alt: Automated systemd self-healing recovery of Proxmox and Docker media services after TrueNAS NFS boot
lang: en
hidden: true
alt_lang_url: /posts/proxmox-truenas-nfs-blackout-recovery-troubleshooting-part-2/
---

[🇺🇦 Читати цю статтю українською мовою](/posts/proxmox-truenas-nfs-blackout-recovery-troubleshooting-part-2/)

---

In [Part 1 of our migration field report](/posts/homelab-migration-truenas-to-proxmox-dockge-part-1-en/), we moved 15+ services off TrueNAS SCALE onto an **HP EliteDesk 800 G4** running **Proxmox VE 9** and **Dockge**. Everything looked flawless — right up until our first **simulated power outage**!

The moment you split compute and storage across two physical machines, you immediately collide with a classic distributed systems headache — a **Boot Race Condition**:
* Our SSD-backed **HP EliteDesk (Proxmox VE 9)** boots in **20–30 seconds**.
* Our spinning-disk **TrueNAS SCALE** box takes **2–3 minutes** to import ZFS pools and bring NFS online (or may even be powered on later!).

Thirty seconds after AC power returns, **Jellyfin / Plex** LXC containers and **Audiobookshelf / Kavita / PhotoPrism / Navidrome** Docker containers boot into *empty* mount folders — resulting in `502 Bad Gateway` errors or broken media indexes.

Today, let's fix this permanently using a **bulletproof `/etc/fstab` and two lightweight `systemd` self-healing daemons**, unpack the sneaky ZFS child-dataset NFS trap, and walk through our cheat sheet of **9 real-world migration gotchas**!

---

## 1. TrueNAS SCALE NFSv4 Setup & The ZFS Child Dataset Trap

To let Proxmox and `ubuntu-docker` access media and backup shares cleanly without `Permission Denied` errors, we exported three NFS shares on TrueNAS (`192.168.50.67`):

| Dataset Path | Network | Advanced Permissions | Consumer |
| :--- | :--- | :--- | :--- |
| `/mnt/storage/proxmox-backups` | `192.168.50.0/24` | `Maproot User: root`, `Maproot Group: wheel` | Proxmox (`proxmox_backups`) |
| `/mnt/storage/Media` | `192.168.50.0/24` | `Mapall User: root`, `Mapall Group: wheel` | `ubuntu-docker` + `pve` (`Jellyfin`, `Plex`) |
| `/mnt/storage/Media/Photos` | `192.168.50.0/24` | `Mapall User: root`, `Mapall Group: wheel` | `ubuntu-docker` (`PhotoPrism`) |

> [!IMPORTANT]
> **Critical ZFS + NFS Gotcha:** If a child ZFS dataset sits inside a parent dataset (in our case `/mnt/storage/Media/Photos` inside `/mnt/storage/Media`), mounting only the parent share will display `Photos` as **completely empty!** NFS does not traverse child ZFS filesystem boundaries automatically — every child dataset must be exported and mounted separately.

### Safe `/etc/fstab` (Never Hang on Boot When NAS Is Off)
Never use plain `nfs defaults 0 0` — if TrueNAS is powered down, your Ubuntu VM will stall for 90 seconds or drop into Emergency Mode.

On the Proxmox host (`pve`) in `/etc/fstab`:
```text
192.168.50.67:/mnt/storage/Media /mnt/truenas-media nfs defaults,_netdev,nofail,x-systemd.automount 0 0
```

Inside `ubuntu-docker` (`VM 101`) in `/etc/fstab`:
```text
192.168.50.67:/mnt/storage/Media /mnt/truenas/media nfs defaults,_netdev,nofail,x-systemd.automount 0 0
192.168.50.67:/mnt/storage/Media/Photos /mnt/truenas/photos nfs defaults,_netdev,nofail,x-systemd.automount 0 0
```

The **`_netdev,nofail,x-systemd.automount`** trio guarantees instant boot even if TrueNAS is offline, and automatically mounts shares on demand the moment the NAS responds.

---

## 2. Defeating the Boot Race Condition with Two `systemd` Self-Healing Watchers

Even with `automount`, containers that started *before* NFS came online hold stale mounts or exit in an error state.

Our clean, zero-overhead solution (~0% CPU) uses two tiny `systemd` daemons watching TrueNAS port `2049` for every **`DOWN → UP`** transition:

![Solving the Post-Blackout NFS Boot Race Condition with systemd Auto-Healing](/assets/img/posts/proxmox-truenas-nfs-race-condition-fix.jpg)
_Fig. 1. Post-blackout behavior before and after: eliminating 502 errors and empty libraries using lightweight systemd NFS watchers_

### Daemon #1 — On the Proxmox Host (`start-media-ct.service`)
First, disable stock on-boot startup for media LXC containers so they never launch against empty folders:
```bash
pct set 102 -onboot 0   # Jellyfin
pct set 103 -onboot 0   # Plex (if installed)
```

Create `/usr/local/bin/start-media-ct.sh`:
```bash
#!/bin/bash
NAS_IP="192.168.50.67"
CHECK_PATH="/mnt/truenas-media/Video"
CONTAINERS=(102 103)
WAS_UP=0

while true; do
    if nc -z -w 2 "$NAS_IP" 2049 2>/dev/null && [ -d "$CHECK_PATH" ] && [ "$(ls -A "$CHECK_PATH" 2>/dev/null)" ]; then
        if [ "$WAS_UP" -eq 0 ]; then
            echo "[$(date)] TrueNAS NFS is UP! Starting/restarting media LXC containers..."
            for ctid in "${CONTAINERS[@]}"; do
                if pct status "$ctid" >/dev/null 2>&1; then
                    if pct status "$ctid" | grep -q "running"; then
                        pct reboot "$ctid"
                    else
                        pct start "$ctid"
                    fi
                fi
            done
            WAS_UP=1
        fi
    else
        WAS_UP=0
    fi
    sleep 15
done
```
*(If you later delete `CT 103`, `if pct status "$ctid"` skips it silently with zero errors!)*

Wrap it in `/etc/systemd/system/start-media-ct.service`:
```ini
[Unit]
Description=Auto-start/restart Proxmox Media LXC when TrueNAS NFS comes UP
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/usr/local/bin/start-media-ct.sh
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Enable it:
```bash
chmod +x /usr/local/bin/start-media-ct.sh
systemctl daemon-reload
systemctl enable --now start-media-ct.service
```

### Daemon #2 — Inside `ubuntu-docker` (`restart-nfs-docker.service`)
Apply the exact same pattern via `/usr/local/bin/restart-nfs-docker.sh` on your Docker VM:

```bash
#!/bin/bash
NAS_IP="192.168.50.67"
MEDIA_CHECK="/mnt/truenas/media/Abooks"
PHOTOS_CHECK="/mnt/truenas/photos"
CONTAINERS="audiobookshelf kavita photoprism navidrome"
WAS_UP=0

while true; do
    if nc -z -w 2 "$NAS_IP" 2049 2>/dev/null \
       && [ "$(ls -A "$MEDIA_CHECK" 2>/dev/null)" ] \
       && [ "$(ls -A "$PHOTOS_CHECK" 2>/dev/null)" ]; then
        if [ "$WAS_UP" -eq 0 ]; then
            echo "[$(date)] TrueNAS NFS mounted! Restarting NFS-dependent Docker containers..."
            docker restart $CONTAINERS
            WAS_UP=1
        fi
    else
        WAS_UP=0
    fi
    sleep 15
done
```

Register `/etc/systemd/system/restart-nfs-docker.service` (with `After=docker.service network-online.target`), run `sudo systemctl enable --now restart-nfs-docker.service`, and **every TrueNAS reboot or power recovery now heals 100% of your media stack automatically!**

---

## 3. Battle-Tested Cheat Sheet: 9 Real Migration Gotchas (Symptom → Fix)

Real migrations always hide sharp edges that polished tutorials gloss over. Here are all nine bugs we actually hit and fixed:

| # | Symptom | Root Cause | 10-Second Fix |
| :--- | :--- | :--- | :--- |
| **1** | Local domains fail, `192.168.50.221:53 connection refused` | A Wi-Fi device grabbed AdGuard's static IP due to an unrestricted router DHCP range | Cap router DHCP at `.199` and reconnect the conflicting device |
| **2** | Firefox Developer Edition fails to resolve `*.home.example.com` | Browser bypasses local AdGuard using **DNS over HTTPS (DoH)** | Disable DoH in Firefox settings or exclude `home.example.com` |
| **3** | `PhotoPrism` crashes on startup (`found a .ppstorage file in the originals path`) | Leftover hidden `.ppstorage` marker file inside migrated photo originals | `rm -f /mnt/truenas/photos/.ppstorage && docker restart photoprism` |
| **4** | `WUD` (What's Up Docker) refuses to boot (`Authentication is mandatory`) | **WUD 9+** enforces mandatory admin credentials out of the box | Add `WUD_AUTH_ADMIN_USER` and `WUD_AUTH_ADMIN_PASSWORD` in `compose.yaml` |
| **5** | `Uptime Kuma` widget in Homepage returns `Status Page Not Found` | Fresh Uptime Kuma v2 doesn't create a status page matching the expected slug | Create `Status Pages → New` in Uptime Kuma with slug `homelab` |
| **6** | `Nginx Proxy Manager` widget in Homepage fails (`Protocol "https:" not supported`) | Widget points to `http://npm.home...` which 301-redirects to `https://` | Point the widget directly to `http://192.168.50.222:81` |
| **7** | Proxmox `VM → Backup` looks completely empty right after a backup succeeds | Top-right `Storage` filter defaults to `local` | Switch the dropdown from `local` to `proxmox_backups` |
| **8** | Jellyfin hides "Cartoons" or mixes Movies & TV Shows | User library permissions or overlapping parent/child folder paths | Separate libraries strictly (`/mnt/Video/{Movies,Series,Mults}`) and check user access |
| **9** | Fresh Ubuntu 24.04 VM shows half the allocated 80 GB disk | Ubuntu Server installer caps the root `/` LVM volume at 50% by default | `sudo lvextend -l +100%FREE -r /dev/ubuntu-vg/ubuntu-lv` |

---

## 4. What's Next on the Upgrade Roadmap

After a week of rock-solid uptime, only fun optimizations remain:
1. **Reclaim 100+ GB on TrueNAS:** Delete the retired stopped Ubuntu VM and legacy TrueNAS Apps once confidence is 100%.
2. **HP RAM & NVMe Upgrade:** Add a second `8 GB DDR4-2666 SO-DIMM` stick → **16 GB RAM** (giving `ubuntu-docker` a generous 8 GB instead of 4 GB) and drop our spare **Samsung 512 GB NVMe** into the open second M.2 slot.
3. **Hardened VPS Pull Backups:** Replace legacy SSH-push VPS backups with **home-initiated Pull backups → TrueNAS** or **Restic + `rest-server` (`--append-only`)** behind NPM so even a compromised VPS cannot wipe historical snapshots.
4. **Local Monitoring Display on HP:** Run a lightweight `btop` console on `tty1` or a `Cage + Chromium` kiosk dashboard (Homepage / Grafana `?kiosk`) without interfering with Jellyfin's Intel QuickSync transcoding.

---

## Final Thoughts

Moving from an all-in-one TrueNAS box to **Proxmox VE 9 (HP 800 G4) + TrueNAS SCALE (ZFS Storage)** is one of the highest-impact upgrades you can make to a homelab. Add **Dockge + WUD** for clean updates and two tiny **`systemd` NFS self-healing watchers**, and your home cloud shrugs off blackouts, NAS reboots, and routine upgrades with zero manual babysitting!

*(Missed the start? Jump back to [Part 1: Architecture, BIOS/WoL, Proxmox VE 9 & 15+ Containers in Dockge](/posts/homelab-migration-truenas-to-proxmox-dockge-part-1-en/)!)*
