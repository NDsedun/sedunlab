---
title: "Automating Your Home Media Library: Deploying the *arr Stack (Seerr + Prowlarr + Radarr + Sonarr) in Docker on Proxmox + TrueNAS + Jellyfin"
date: 2026-12-18 19:05:00 +0200
categories: [homelab, docker]
tags: [arr-stack, seerr, prowlarr, radarr, sonarr, jellyfin, proxmox, truenas, docker, homelab]
image:
  path: /assets/img/posts/arr-stack-seerr-proxmox-jellyfin-cover.jpg
  alt: Home Media Library Automation - Seerr, Prowlarr, Radarr, and Sonarr on Proxmox VE 9, TrueNAS, and Jellyfin
lang: en
hidden: true
alt_lang_url: /posts/arr-stack-seerr-prowlarr-radarr-sonarr-proxmox-truenas-guide/
---

[🇺🇦 Читати цю статтю українською мовою](/posts/arr-stack-seerr-prowlarr-radarr-sonarr-proxmox-truenas-guide/)

---

Following our [full homelab migration](/posts/homelab-migration-truenas-to-proxmox-dockge-part-1-en/) onto an **HP EliteDesk 800 G4** (`Proxmox VE 9`) paired with **TrueNAS SCALE** ZFS storage and **Jellyfin** with Intel QuickSync, one final piece remained — eliminating manual sorting, renaming, and library wrangling.

The goal is simple: turn your local **Jellyfin** instance into a seamless, self-hosted automated media hub. Open the polished **`Seerr`** web UI from your phone or browser (at home or over VPN), tap **`Request`** on a movie or TV series, and let the pipeline locate the exact quality and language release, queue it on TrueNAS, move it atomically in milliseconds, and sync it straight into `Jellyfin`!

Today, let's walk through a production-tested **`Seerr` + `Prowlarr` + `Radarr` + `Sonarr`** stack in **Dockge**, the golden rule for zero-copy atomic moves over TrueNAS NFS, multi-language filtering with **Custom Formats**, and **6 real-world gotchas** we hit along the way!

---

## 1. Pipeline Architecture: Who Does What

This deployment builds directly onto our two-tier homelab layout:
* **`ubuntu-docker` (`VM 101`, `192.168.50.222`)** — runs all 4 `*arr` containers cleanly under Dockge.
* **`TrueNAS SCALE` (`192.168.50.67`)** — hosts the ZFS dataset `/mnt/storage/Media` plus a local **Transmission** client so heavy download writes stay local to the NAS disks instead of bouncing twice across gigabit LAN.
* **`Jellyfin` (`CT 102`, `192.168.50.223`)** — dedicated LXC container with hardware Intel QuickSync (`UHD 630`).

![Home Media Automation Pipeline (*arr Stack + Jellyfin)](/assets/img/posts/arr-stack-automation-pipeline-diagram.jpg)
_Fig. 1. End-to-end automation pipeline: from tapping Request in Seerr to instant availability inside Jellyfin_

Component breakdown:
* **`Seerr` (`:5055`)** — *the unified successor that officially merged legacy `Jellyseerr` and `Overseerr`!* Provides discovery, trending catalogs, user requests, and two-way `Jellyfin` library sync (automatically flagging existing titles as `Available`).
* **`Prowlarr` (`:9696`)** — centralized indexer manager. Configure indexers once in `Prowlarr`, and `Full Sync` pushes them automatically to both `Radarr` and `Sonarr`.
* **`Radarr` (`:7878`)** — automates **movie** library organization, quality upgrades, and clean naming.
* **`Sonarr` (`:8989`)** — automates **TV series** tracking, season monitoring, and episode imports.

---

## 2. The Golden Rule for TrueNAS + NFS: One Shared Root Mount (`/data`)

The classic mistake 90% of newcomers make is mounting two separate paths into `Radarr` and `Sonarr` (like `/downloads` and `/movies`). When Linux sees two separate mount points (or two separate ZFS datasets), moving a finished 40 GB 4K movie forces your Docker VM to **read all 40 GB from TrueNAS over the LAN and write all 40 GB right back to TrueNAS!**

The fix is simple: keep your temporary download directory and your final library inside the **exact same ZFS dataset** (`/mnt/storage/Media`), mounted into your containers as **one unified `/data` root**:

```text
/mnt/storage/Media/           (TrueNAS)  →  /mnt/truenas/media (ubuntu-docker)  →  /data (Radarr/Sonarr)
├── TMP/                      ← Transmission download target (/data/TMP)
└── Video/
    ├── Movies/               ← Radarr library root (/data/Video/Movies)
    ├── Series/               ← Sonarr library root (/data/Video/Series)
    └── Mults/                ← Kids & Animation
```

![TrueNAS + Docker NFS: Why a Single Mount (/data) Matters](/assets/img/posts/truenas-nfs-atomic-move-hardlinks.jpg)
_Fig. 2. Why a single `/data` mount matters: atomic moves and hardlinks finish in under 0.1 seconds inside ZFS with zero network copying_

---

## 3. Deploying in Dockge: Unified `compose.yaml`

The complete stack (`Prowlarr` + `Radarr` + `Sonarr` + `Seerr`) idles at roughly **500–750 MiB RAM** *(if running alongside 15+ other containers on a Proxmox mini-PC like the HP EliteDesk 800 G4, upgrading host RAM to 16 GB provides comfortable headroom)*.

### Pre-Create the `Seerr` Config Directory (UID 1000)
`Seerr` runs as the built-in `node` user (`UID 1000`). Pre-create its config directory with matching ownership so it doesn't crash with `Permission Denied` on first boot:

```bash
sudo mkdir -p /opt/stacks/arr/seerr/config
sudo chown -R 1000:1000 /opt/stacks/arr/seerr/config
```

### The `arr` Stack in Dockge (`/opt/stacks/arr/compose.yaml`)

```yaml
services:
  prowlarr:
    image: lscr.io/linuxserver/prowlarr:latest
    container_name: prowlarr
    restart: unless-stopped
    ports:
      - "9696:9696"
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Kyiv
    volumes:
      - ./prowlarr/config:/config

  radarr:
    image: lscr.io/linuxserver/radarr:latest
    container_name: radarr
    restart: unless-stopped
    ports:
      - "7878:7878"
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Kyiv
    volumes:
      - ./radarr/config:/config
      - /mnt/truenas/media:/data

  sonarr:
    image: lscr.io/linuxserver/sonarr:latest
    container_name: sonarr
    restart: unless-stopped
    ports:
      - "8989:8989"
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Kyiv
    volumes:
      - ./sonarr/config:/config
      - /mnt/truenas/media:/data

  seerr:
    image: ghcr.io/seerr-team/seerr:latest
    container_name: seerr
    init: true
    restart: unless-stopped
    ports:
      - "5055:5055"
    environment:
      - TZ=Europe/Kyiv
      - LOG_LEVEL=info
    volumes:
      - ./seerr/config:/app/config
```

> [!TIP]
> **Blackout resilience tip:** Because `radarr` and `sonarr` depend on the TrueNAS NFS share (`/mnt/truenas/media`), add `radarr sonarr` to our `systemd` self-healing script `/usr/local/bin/restart-nfs-docker.sh` from [Part 2 of our migration guide](/posts/proxmox-truenas-nfs-blackout-recovery-troubleshooting-part-2-en/). Whenever TrueNAS recovers after a power outage, both restart cleanly against the live share!

---

## 4. Wiring All 4 Services Together (Step-by-Step)

### Step 1: `Radarr` (`:7878`) & `Sonarr` (`:8989`)
1. **Root Folders (`Settings → Media Management → Add Root Folder`):**
   * `Radarr`: **`/data/Video/Movies`**
   * `Sonarr`: **`/data/Video/Series`**
2. **Download Client (`Settings → Download Clients → + → Transmission`):**
   * **Host:** `192.168.50.67` *(TrueNAS)* | **Port:** `30096` (or `9091`) | **URL Base:** `/transmission/`.
   * **Remote Path Mappings** (at the bottom of the same page — essential if Transmission on TrueNAS sees downloads under a different internal path like `/downloads` instead of `/data/TMP`):
     * `Host`: `192.168.50.67` | `Remote Path`: `/downloads/` | `Local Path`: `/data/TMP/`.
3. Copy the **`API Key`** under `Settings → General → Security` from both apps.

### Step 2: `Prowlarr` (`:9696`) — Internal Docker Networking
Under **`Settings → Apps → +`**, link `Radarr` and `Sonarr`.  
**Key best practice:** because all 4 containers share a Docker bridge network, always use their **internal container service names** instead of external reverse-proxy URLs:
* **Prowlarr Server:** `http://prowlarr:9696`
* **Radarr Server:** `http://radarr:7878` + `API Key` (`Sync Level: Full Sync`)
* **Sonarr Server:** `http://sonarr:8989` + `API Key` (`Sync Level: Full Sync`)

Add your indexers from the left sidebar (**`Indexers → + Add Indexer`**), assigning lower numeric priorities (e.g., `Indexer Priority: 1`) to preferred regional indexers and higher numbers (`50`) to general fallbacks. `Prowlarr` syncs them into both apps automatically.

### Step 3: Preferred Audio Language Filtering (`Custom Formats`)
In modern `Radarr` and `Sonarr v4`, **`Custom Formats`** are the cleanest way to prioritize or enforce a specific audio language (for example, Ukrainian dubbing):

1. **`Settings → Custom Formats → +`:**
   * **Name:** `Ukrainian` *(or your target language)*
   * **`+ Add Condition` → `Release Title`:**
     * **Name:** `UKR`
     * **Regular Expression:** `\b(ukr|ukrainian|укр|ua)\b`
2. **`Settings → Profiles` → open your quality profile (e.g., `HD-1080p`):**
   * Assign **`1000`** points to your `Ukrainian` Custom Format.
   * Set **`Minimum Custom Format Score`**:
     * **`1000`** — strictly require releases containing your target language.
     * **`0`** — strongly prioritize your target language, while falling back to original audio if unavailable.
   * In `Radarr`, keep the profile's `Language` dropdown set to **`Any`** so it doesn't fight your Custom Format score.

> [!IMPORTANT]
> **Multi-audio trap to avoid:** Never add a negative penalty Custom Format for other languages present in multi-audio releases! High-quality BDRip/WEB-DL releases frequently bundle multiple audio tracks (e.g., dual or triple audio tags in the release name), and a negative penalty would silently reject your best matches.

### Step 4: `Seerr` (`:5055`) — Discovery UI & `Jellyfin` Sync
1. Open `http://192.168.50.222:5055` → **`Sign in with Jellyfin`**:
   * **Jellyfin URL:** `http://192.168.50.223` | **Port:** `8096`
   * **Email Address:** must be populated with a valid-format email (e.g., `admin@example.com`), otherwise the `Sign In` button remains disabled!
   * Enter your Jellyfin admin credentials → **`Sign In`**.
2. On **Configure Media Server**, toggle your libraries (`Movies`, `Series`, `Animation`) and click **`Sync Libraries`**.
3. On **Configure Services**, add `Radarr` (`Host: radarr`, `Port: 7878`, `/data/Video/Movies`, **`Default Server`** ✅) and `Sonarr` (`Host: sonarr`, `Port: 8989`, `/data/Video/Series`, **`Default Server`** ✅).

To reach `Seerr` cleanly from your phone on the go, route **`requests.home.example.com`** through [Nginx Proxy Manager](/posts/local-domains-adguard-nginx-proxy-en/) strictly over WireGuard or [NetBird](/posts/netbird-vs-tailscale-headscale-self-hosted-vpn-guide-en/) (zero open router ports!), wire up live widgets in **Homepage**, and let **WUD** alert you whenever new container images ship.

---

## 5. Field Cheat Sheet: 6 Real-World Gotchas (Symptom → Fix)

| Situation | Root Cause | Quick Fix |
| :--- | :--- | :--- |
| Can't find official **`Jellyseerr`** anymore | `Jellyseerr` and `Overseerr` officially merged | Pull the unified **`ghcr.io/seerr-team/seerr:latest`** image |
| **`Sign In`** button stays greyed out in `Seerr` | Empty **`Email Address`** field | Enter any valid-format email (e.g. `admin@example.com`), even for local Jellyfin auth |
| `Unable to connect to proxy` adding an indexer in `Prowlarr` | Accidentally opened `Settings → Indexers → Indexer Proxies` | Add indexers via the main left sidebar: **`Indexers → + Add Indexer`** |
| `Prowlarr URL is invalid` when linking `Radarr`/`Sonarr` | Used an external reverse-proxy URL or HTTPS | Use internal Docker service hostnames: `http://prowlarr:9696`, `http://radarr:7878`, `http://sonarr:8989` |
| Title added to `Radarr`, but nothing starts downloading | Quality profile or `Minimum Custom Format Score` mismatch | Open the movie → **`Search → Interactive Search`** and hover over the red `!` icon to see the exact rejection reason |
| Multi-audio releases in your language get rejected | Negative penalty Custom Format on secondary languages | Drop negative penalties; award **`+1000`** via regex and set `Minimum Score: 1000` |

---

## Wrapping Up

The complete **`Seerr + Prowlarr + Radarr + Sonarr`** stack deploys cleanly in Dockge in ten minutes, uses under 750 MB RAM, avoids gigabit LAN copy loops thanks to a single `/data` ZFS mount, and plugs directly into hardware-accelerated `Jellyfin`. Requesting and organizing media for the whole household truly becomes a one-tap experience! 🎬🍿
