---
title: "Proxmox VE Deep Dive: LXC vs VM — Where to Run Docker, AdGuard Home on 60 MB RAM & Intel QuickSync Passthrough"
date: 2026-12-01 10:05:00 +0200
categories: [homelab, devops]
tags: [proxmox, lxc, vm, docker, quicksync, adguard, jellyfin, homelab, virtualization, linux]
image:
  path: /assets/img/posts/proxmox-lxc-vs-vm-docker-quicksync-cover.jpg
  alt: Proxmox VE - Comparing LXC containers and KVM Virtual Machines for Docker, AdGuard Home, and Intel QuickSync
lang: en
hidden: true
alt_lang_url: /posts/proxmox-lxc-vs-vm-docker-quicksync-guide/
---

[🇺🇦 Читати цю статтю українською мовою](/posts/proxmox-lxc-vs-vm-docker-quicksync-guide/)

---

In our [previous guide on homelab evolution](/posts/homelab-separation-truenas-proxmox-minipc-guide-en/), we explored why decoupling compute workloads from TrueNAS onto a dedicated 1-liter mini-PC running **Proxmox VE** is the ultimate architectural upgrade. Yet the moment you log into a fresh Proxmox web UI, you face the fundamental design question every homelabber hits on day one:

> **"Should I deploy a full Virtual Machine (VM) or an LXC container? And where does Docker actually belong — inside an LXC or inside a VM?"**

Making the wrong call early can either burn half of your mini-PC's RAM on unnecessary virtualization overhead or leave you troubleshooting cryptic kernel and storage errors after a routine host update.

Today, we will break everything down systematically: comparing **LXC vs KVM VM** with real-world metrics, settling the eternal Docker debate, spinning up a rock-solid **AdGuard Home instance on ~60 MB of RAM** in three minutes, and configuring clean **Intel QuickSync (`/dev/dri`) passthrough** for effortless 4K hardware transcoding.

![Proxmox VE Architecture: LXC Containers vs KVM Virtual Machines](/assets/img/posts/proxmox-lxc-vs-vm-architecture-infographic.jpg)
_Fig. 1. Proxmox VE stack comparison: ultra-lightweight shared-kernel LXC containers versus full KVM VM isolation_

---

## 1. LXC vs KVM VM: Understanding the Core Difference

Proxmox VE unites two fundamentally different virtualization paradigms under a single web dashboard, each engineered for distinct workloads:

* **LXC (Linux Containers)** provide OS-level virtualization. A container **does not run its own Linux kernel** — it shares the Proxmox host kernel while leveraging `namespaces` and `cgroups` for process, filesystem, and network isolation. The result is an extraordinarily lean Linux environment with near-zero overhead.
* **KVM VM (Virtual Machine)** delivers full hardware-assisted virtualization. Every VM boots its own virtual BIOS/UEFI, virtualized hardware devices, and a **completely independent OS kernel** (Ubuntu, Debian, Windows, BSD, or anything else).

Here is how both stack up side-by-side on identical hardware (comparing minimal `Debian 12` / `Ubuntu 24.04` deployments):

| Feature | LXC Container (Unprivileged) | KVM Virtual Machine |
| :--- | :--- | :--- |
| **OS Kernel** | Shared with Proxmox host (Linux only) | Completely independent (Linux, Windows, BSD) |
| **Idle RAM Usage** | **40–80 MB** | **350–450 MB** (minimal Ubuntu Server) |
| **Boot Time** | **1–3 seconds** | **15–25 seconds** |
| **Isolation & Security** | High (when `Unprivileged`), shared kernel | Maximum (hardware-enforced KVM isolation) |
| **iGPU Sharing (QuickSync)** | **Shared** across multiple containers at once | Typically **exclusive** (VFIO PCIe passthrough) |
| **NFS / SMB Mounts** | Requires host-level bind mounts (`mp0:`) | Native mounting via `/etc/fstab` |
| **Dynamic RAM/CPU Scaling** | Instant, zero downtime | Requires hotplug setup or reboot |
| **Cluster Live Migration** | Restart-based (brief pause) | True zero-downtime live migration |

The resource density gap is dramatic: on a 16 GB mini-PC where three or four heavyweight VMs already consume noticeable headroom, you can effortlessly run a **dozen LXC containers** while barely moving the memory gauge.

---

## 2. The Eternal Debate: Docker in LXC vs Docker in VM

Browse Reddit, the Proxmox forums, or YouTube and you will find fierce debates over running Docker inside LXC containers to reclaim ~400 MB of RAM versus dedicating a clean Linux VM to Docker Engine.

**What is the official Proxmox VE stance?**  
The Proxmox documentation states clearly:
> *"If you want to run application containers, for example, Docker images, it is recommended that you run them inside a Proxmox QEMU VM. This will give you all the advantages of application containerization, while also providing the benefits that VMs offer, such as strong isolation from the host and the ability to live-migrate."*

Why does "Docker inside LXC" frequently introduce friction over months of operation? Here are **four real-world pitfalls**:

1. **Fragility Across Proxmox Kernel Updates:** Because LXC shares the host kernel, major Proxmox kernel upgrades (or `AppArmor` / `cgroup v2` behavior shifts) can unexpectedly break `overlay2` storage drivers or `iptables`/`nftables` networking inside nested Docker containers. Inside a VM, your Ubuntu kernel evolves strictly on its own predictable schedule.
2. **Container-in-Container Complexity:** Running Docker inside LXC requires enabling `nesting=1` and `keyctl=1`, and many users end up switching the container to **`Privileged`** mode just to resolve permission glitches — dramatically weakening security isolation against container escapes.
3. **NFS/SMB Volume Headaches:** If your media library or persistent data lives on TrueNAS, an *unprivileged* LXC blocks direct `mount -t nfs` calls inside the container. Every share must first be mounted on the Proxmox host and then bind-mounted into the LXC.
4. **Cleaner Maintenance & Rollbacks:** When Docker storage grows and you need to [clean up a bloated `/var/lib/docker/overlay2` directory](/posts/docker-disk-cleanup-overlay2-storage-guide-en/) or upgrade the Docker Engine, doing so inside an isolated VM backed by a 2-second Proxmox snapshot keeps your hypervisor untouched.

### The Golden Hybrid Architecture for a Mini-PC

Rather than going "all-LXC" or "all-VM," the cleanest homelab pattern combines the strengths of both:

* **Unprivileged LXC Containers** — for ultra-lean 24/7 core infrastructure and hardware-accelerated media engines:
  * `AdGuard Home` (network-wide DNS);
  * `Tailscale` (Subnet Router / Exit Node);
  * `Jellyfin` or `Plex` (taking advantage of shared Intel QuickSync iGPU access).
* **One Dedicated KVM VM (Ubuntu 24.04 LTS / Debian 12 + Docker)** — for your entire Docker Compose application stack:
  * `Nginx Proxy Manager`, `Vaultwarden`, `Grafana + Prometheus`, `CouchDB`, `Umami`, `Homepage`, `Uptime Kuma`, `Tuya Dashboard`, etc.

You spend just ~430 MB on a single bulletproof Docker VM, enjoy rock-solid kernel stability, and keep critical home networking (DNS + VPN) isolated in tiny LXC containers unaffected by Docker maintenance or reboots.

---

## 3. Hands-On #1: Deploying AdGuard Home in an LXC on ~60 MB RAM

Let's isolate the most critical piece of household networking — your DNS ad-blocker — into its own dedicated micro-container.

### Step 1: Create an Unprivileged LXC
1. In the Proxmox GUI, download a lightweight OS template: `local (pve) → CT Templates → Templates → debian-12-standard` → **Download**.
2. Click **Create CT** in the top-right corner and configure:
   * **General:** Hostname `adguard-dns`, ensure **`Unprivileged container`** stays checked.
   * **Template:** `debian-12-standard`.
   * **Disks:** `4 GiB` (plenty of room for query logs and filters).
   * **CPU:** `1 core`.
   * **Memory:** `256 MiB` (Swap: `256 MiB`) — real-world usage with Debian + AdGuard hovers around **55–70 MiB RAM**!
   * **Network:** Assign a **static IP** on your LAN (e.g., `192.168.50.53/24`) and set your router as Gateway (`192.168.50.1`).
   * **DNS:** Point the container's own resolver to a public fallback (`1.1.1.1`) so it can pull updates even if AdGuard is temporarily stopped.

### Step 2: Set Boot Priority
Immediately after creation, open **`CT → Options → Start/Shutdown order`**:
* **Start at boot:** `Yes`
* **Start/Shutdown order:** `1` *(DNS must always come online first after a power outage!)*

### Step 3: Install AdGuard Home
Start the container, open its **Console**, and run the official installer:

```bash
apt update && apt upgrade -y
apt install -y curl ca-certificates

# Official AdGuard Home installation script
curl -s -S -L https://raw.githubusercontent.com/AdguardTeam/AdGuardHome/master/scripts/install.sh | sh -s -- -v
```

Within 30 seconds, the setup wizard is live at `http://<CT_IP>:3000`. Configure your admin credentials and listening interface, and you now have a resilient DNS server that:
* boots in **2 seconds**;
* consumes **~60 MB RAM** and **0.1% CPU**;
* backs up cleanly to TrueNAS in 3 seconds (~150 MB compressed).

> [!TIP]
> **What about Proxmox VE Helper-Scripts?**  
> Community automation scripts (`community-scripts.github.io/ProxmoxVE`) can deploy AdGuard Home, Tailscale, or Jellyfin in a single command from the Proxmox shell. They are tremendously convenient, though a good security habit is to **always inspect the script source on GitHub** before piping anything to `bash` as `root` on your hypervisor.

---

## 4. Hands-On #2: Painless Intel QuickSync (UHD 630 / N100) Passthrough

A major motivation for choosing a corporate mini-PC like the **HP EliteDesk 800 G4 (Intel i5-8500 / UHD 630)** or an **Intel N100** box is **Intel QuickSync Video (QSV)**. Hardware transcoding lets you stream demanding 4K HDR HEVC (10-bit) movies to phones or remote tablets while keeping CPU load below 10%.

This is where LXC truly shines:

![Intel QuickSync iGPU Passthrough Diagram in Proxmox VE](/assets/img/posts/proxmox-intel-quicksync-passthrough-diagram.jpg)
_Fig. 2. Intel QuickSync access paths in Proxmox: shared LXC device bind mount versus exclusive VFIO PCIe passthrough to a VM_

With full **VM PCIe Passthrough (VFIO)**, the integrated GPU is claimed **exclusively** by a single virtual machine. By contrast, passing `/dev/dri` into **Unprivileged LXC containers** allows the exact same **Intel UHD 630** chip to accelerate **Jellyfin/Plex** and **Immich/PhotoPrism** simultaneously!

Modern **Proxmox VE 8.1+ and Proxmox VE 9** have retired the old manual `lxc.cgroup2.devices.allow: c 226:128 rwm` boilerplate. Everything is now native and clean.

### Step 1: Verify the GPU Nodes on the Proxmox Host
Open the **Shell** on your `pve` host and confirm the Linux `i915` driver exposes the render device:

```bash
ls -la /dev/dri
```

Expected output:
```text
drwxr-xr-x  3 root root        100 Dec  1 09:10 .
drwxr-xr-x 18 root root       4100 Dec  1 09:10 ..
drwxr-xr-x  2 root root         80 Dec  1 09:10 by-path
crw-rw----  1 root video  226,   0 Dec  1 09:10 card0
crw-rw----  1 root render 226, 128 Dec  1 09:10 renderD128
```

Note the two device nodes: **`/dev/dri/renderD128`** (the primary render node) and **`/dev/dri/card0`**.

### Step 2: Check `video` and `render` GIDs Inside Your LXC
Inside your **Unprivileged LXC** (e.g., CT `102` running Debian 12 / Ubuntu 24.04 for Jellyfin), inspect the group IDs:

```bash
getent group video render
```

Example output inside the container:
```text
video:x:44:
render:x:104:
```
*(Depending on the distro version, the `render` GID might be `104`, `105`, or `993` — always use the exact number reported inside your container!)*

### Step 3: Add Device Passthrough in Proxmox
Shut down CT `102`. Add both devices via the Proxmox Web UI under **`CT 102 → Resources → Add → Device Passthrough`**, or append two clean lines to `/etc/pve/lxc/102.conf` on the Proxmox host:

```ini
dev0: /dev/dri/card0,gid=44
dev1: /dev/dri/renderD128,gid=104
```

That's it! Proxmox automatically handles unprivileged UID/GID mapping and `cgroup2` permissions safely without needing a privileged container.

### Step 4: Install Drivers and Verify Transcoding
Boot CT `102`, open its console, add your media service user (e.g., `jellyfin`) to the `render` and `video` groups, and install the Intel Media Driver:

```bash
apt update
apt install -y intel-media-va-driver-non-free vainfo

# For Jellyfin:
usermod -aG render,video jellyfin
systemctl restart jellyfin
```

Run a quick verification check:
```bash
vainfo --display drm --device /dev/dri/renderD128
```

A healthy setup outputs the supported hardware encoding and decoding profiles:
```text
vainfo: Driver version: Intel iHD driver for Intel(R) Gen Graphics
VAProfileH264Main               : VAEntrypointVLD
VAProfileH264Main               : VAEntrypointEncSliceLP
VAProfileHEVCMain               : VAEntrypointVLD
VAProfileHEVCMain10             : VAEntrypointVLD
VAProfileHEVCMain10             : VAEntrypointEncSliceLP
VAProfileVP9Profile2            : VAEntrypointVLD
```

Seeing **`VAProfileHEVCMain10`** confirms full 10-bit 4K HEVC QuickSync support! Inside Jellyfin (`Dashboard → Playback → Transcoding`), select **Intel QuickSync (QSV)**, enable hardware decoding for H264 / HEVC / HEVC 10bit, and save.

> [!TIP]
> **How to prove 100% that transcoding runs on the GPU, not the CPU:**  
> Install `intel-gpu-tools` on the Proxmox host and monitor real-time hardware engine utilization while streaming a 4K movie:
> ```bash
> apt install -y intel-gpu-tools
> intel_gpu_top
> ```
> You will see the **`Video`** (and **`Render/3D`**) engine spike to 20–60% while your CPU cores stay cool and quiet at 5–8%!

---

## 5. Three Proxmox Pro-Tips That Save Hours of Debugging

### 1. Mounting TrueNAS NFS Media Shares in an Unprivileged LXC
Attempting to run `mount -t nfs` directly inside an unprivileged LXC returns `Operation not permitted` by kernel design.

The clean, secure pattern:
1. Mount the TrueNAS NFS media share on the **Proxmox host** via `Datacenter → Storage → Add → NFS` (for example, ID `truenas-media`, mounted at `/mnt/pve/truenas-media`) or host `/etc/fstab`.
2. Bind-mount that directory into LXC `102` with a single command on the Proxmox shell:
   ```bash
   pct set 102 -mp0 /mnt/pve/truenas-media,mp=/mnt/media,ro=1
   ```
   *(The `ro=1` flag mounts your media library **read-only** — an effortless safeguard against a misbehaving media app accidentally deleting movies or family photos!)*

### 2. Orchestrated Startup Order
When power returns after an outage, your services should boot in a deterministic sequence so apps never fail due to missing DNS:
* **Order 1:** `AdGuard Home` (LXC) — `Startup delay: 5s`.
* **Order 2:** `Tailscale` (LXC) — `Startup delay: 5s`.
* **Order 3:** `Docker Host` (Ubuntu VM) — `Startup delay: 15s`.
* **Order 4:** `Jellyfin` (LXC) — gives TrueNAS time to bring network shares online.

### 3. `Snapshot` Backup Mode + `ZSTD` Compression
Under `Datacenter → Backup`, configure a nightly schedule targeting your TrueNAS NFS backup dataset:
* **Compression:** `ZSTD (fast and good)` — best balance of CPU efficiency and small archive size.
* **Mode:** `Snapshot` — zero-downtime live backups (make sure `qemu-guest-agent` is installed on your VMs).
* **Retention:** e.g., `Keep Last: 5` or `Keep Daily: 7, Keep Weekly: 4` so backups never fill up your NAS pool.

---

## Summary: Quick Placement Cheat Sheet

Whenever you add a new self-hosted tool to your homelab, use this straightforward decision matrix:

| Service Type | Recommended Target | Why |
| :--- | :--- | :--- |
| **AdGuard Home / Pi-hole** | **Unprivileged LXC** | ~60 MB RAM, 2-second boot, decoupled from Docker VM |
| **Tailscale / Cloudflared** | **Unprivileged LXC** | Minimal footprint, always-on remote LAN access |
| **Jellyfin / Plex** | **Unprivileged LXC** | Clean shared access to Intel QuickSync `/dev/dri` |
| **Nginx Proxy Manager, Vaultwarden, Grafana, Umami, CouchDB, Immich** | **Ubuntu KVM VM + Docker** | Officially recommended by Proxmox, rock-solid kernel isolation, effortless upgrades |
| **Testing new OSes / Sandboxes** | **KVM VM** | 2-second snapshots, instant rollback, zero risk to host |

Pairing ultra-lean **LXC containers** for networking and media with one tidy **KVM VM** for Docker Compose turns an affordable 1-liter corporate mini-PC into an enterprise-grade home cloud!
