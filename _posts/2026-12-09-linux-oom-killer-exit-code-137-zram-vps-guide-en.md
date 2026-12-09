---
title: "Exit Code 137 & Linux OOM Killer: Why Your Containers Silently Die Overnight (and How to Double VPS RAM with ZRAM in 2 Minutes)"
date: 2026-12-09 20:35:00 +0200
categories: [linux, devops]
tags: [linux, oom-killer, zram, docker, exit-code-137, vps, memory, performance, systemd, troubleshooting]
image:
  path: /assets/img/posts/linux-oom-killer-zram-cover.jpg
  alt: Linux OOM Killer (Exit Code 137) and ZRAM compressed memory on VPS and Linux servers
lang: en
hidden: true
alt_lang_url: /posts/linux-oom-killer-exit-code-137-zram-vps-guide/
---

[🇺🇦 Читати цю статтю українською мовою](/posts/linux-oom-killer-exit-code-137-zram-vps-guide/)

---

Sound familiar? You wake up, open your website or homelab dashboard, and your PostgreSQL database or primary Docker container is dead. You rush to inspect `docker logs`, expecting a stack trace or warning… **and find absolute silence.** Zero error messages. Just one cryptic line in `docker ps -a`:

```text
Exited (137) 4 hours ago
```

Whenever you see **`Exit Code 137`**, your application didn't crash on its own. It was silently executed by the Linux kernel's **OOM Killer (Out-Of-Memory Killer)**.

Today, let's run a rapid systems investigation: why the OOM Killer almost always assassinates your most important database first, how to pull forensic proof in five seconds, how to armor critical services, and how to **double your effective VPS RAM in 2 minutes using ZRAM (`zstd`)** — with zero SSD wear and zero plan upgrades!

---

## 1. What Is Exit Code 137 (and Why Does Your Database Die First)?

**`137`** isn't random magic — it's simple POSIX math:
* `128 + 9 = 137`, where **`9`** is **`SIGKILL` (`kill -9`)**.

Unlike a graceful `SIGTERM` (signal 15), `SIGKILL` **cannot be caught or ignored**. The application gets zero chance to close connections, flush buffers, or write a final log line — the kernel wipes it out in microseconds.

![Anatomy of Exit Code 137: How Linux OOM Killer Works](/assets/img/posts/linux-oom-killer-exit-137-flow.jpg)
_Fig. 1. Anatomy of Exit Code 137: once RAM and swap hit 100%, the kernel scores every process and sends SIGKILL to the biggest memory consumer_

### Why Your Database Is Target #1
When free memory (plus swap) hits zero, the Linux kernel faces a stark choice: freeze completely (`Kernel Panic`), or sacrifice a running process to reclaim memory.

The kernel scans every process and assigns a "badness" score (**`oom_score`**, from `0` to `1000`). The rule is brutally simple: **the higher the percentage of RAM a process uses, the higher its `oom_score`**.
* A leaky background cron job might bloat to 300 MB and escape notice.
* Meanwhile, **PostgreSQL, MySQL, Immich, or Redis** — legitimately holding 1.2 GB of working cache — rockets straight to the #1 spot on the hit list and takes the bullet first!

---

## 2. 10-Second Forensics: Catching the OOM Killer Red-Handed

Confirm whether the OOM Killer struck rather than an app bug or host reboot:

### 1. Check the Kernel Ring Buffer (Fastest Method):
```bash
sudo dmesg -T | grep -iE "killed process|out of memory|oom"
```
Or via `journalctl` (persists across reboots):
```bash
sudo journalctl -k --grep="Out of memory|Killed process" -n 20
```

You will immediately spot the smoking gun:
```text
[Wed Dec  9 03:14:22 2026] Out of memory: Killed process 4812 (postgres) total-vm:2412080kB, anon-rss:1184320kB, oom_score_adj:0
```

### 2. Inspect a Specific Docker Container:
```bash
docker inspect <container_name> --format='OOMKilled={{.State.OOMKilled}} ExitCode={{.State.ExitCode}}'
```
Seeing **`OOMKilled=true ExitCode=137`** closes the case!

### 3. Who Is Next in Line Right Now?
Run this quick one-liner to display the Top 10 processes currently carrying the highest OOM risk on your server:

```bash
for pid in /proc/[0-9]*; do
  [ -r "$pid/oom_score" ] && printf "%4d  %4d  %s\n" \
    "$(cat "$pid/oom_score")" \
    "$(cat "$pid/oom_score_adj")" \
    "$(tr '\0' ' ' < "$pid/cmdline" | cut -c1-60)"
done | sort -rn | head -n 10
```
*(Column 1: current `oom_score`, Column 2: manual `oom_score_adj`, Column 3: process command).*

---

## 3. The 2-Minute Upgrade: Linux ZRAM Instead of Slow Disk Swap

On budget VPS boxes (1–4 GB RAM) or Proxmox VMs, most admins reflexively create a disk `/swapfile`. Today, however, Linux ships a dramatically faster alternative built straight into the kernel: **ZRAM**.

**How ZRAM works:**  
Instead of paging cold memory out to a slow SSD (burning flash endurance and causing severe I/O freezes), ZRAM creates a compressed block device **directly inside RAM** using the blazing-fast **`zstd`** algorithm.
* Typical app heaps, Node/Python processes, and caches compress at a **2.5× to 3× ratio**!
* Access latency is measured in **microseconds** (orders of magnitude faster than NVMe disk swap).
* **Zero SSD writes!** (Ideal for consumer NVMe drives in mini-PCs and Raspberry Pi nodes).

![Traditional Disk Swap vs Linux ZRAM Comparison](/assets/img/posts/disk-swap-vs-zram-comparison.jpg)
_Fig. 2. Disk Swap vs. Linux ZRAM: in-RAM zstd compression yields 2–3× effective memory capacity with zero disk wear_

### Enable ZRAM on Ubuntu / Debian in 60 Seconds
The cleanest modern approach uses **`systemd-zram-generator`**:

```bash
sudo apt update && sudo apt install -y systemd-zram-generator
```

Create `/etc/systemd/zram-generator.conf`:
```ini
[zram0]
# Allocate up to 100% of physical RAM for compressed ZRAM (memory is only consumed dynamically!)
zram-size = min(ram, 8192)
compression-algorithm = zstd
swap-priority = 100
```

Activate and inspect it live:
```bash
sudo systemctl daemon-reload
sudo systemctl start systemd-zram-setup@zram0.service
zramctl
```

Sample output from `zramctl`:
```text
NAME       ALGORITHM DISKSIZE  DATA  COMPR  TOTAL STREAMS MOUNTPOINT
/dev/zram0 zstd            4G 512.4M 164.8M 171.2M       4 [SWAP]
```
Look at that ratio: **512 MB of memory compressed down to just 164 MB of physical RAM** (>3× savings!).

> [!TIP]
> **Essential Kernel Tuning for ZRAM:**  
> Default Linux sysctl values assume slow spinning disks and hesitate to swap. Optimize for ZRAM by creating `/etc/sysctl.d/99-zram.conf`:
> ```ini
> vm.swappiness = 150
> vm.page-cluster = 0
> vm.vfs_cache_pressure = 100
> ```
> Apply immediately: `sudo sysctl --system`.  
> *(Modern Linux kernels accept `vm.swappiness` up to `200`, while `page-cluster = 0` disables multi-page read-ahead overhead that slows down random-access ZRAM!)*

---

## 4. Bulletproof Critical Services & Cap Runaway Containers

ZRAM absorbs unexpected memory spikes, while smart defense-in-depth stops any single rogue container from taking down the entire host:

### 1. Set Hard Memory Caps in `docker-compose.yml`
Prevent a memory-hungry ML worker or build job from starving the rest of your VPS by defining `mem_limit`:

```yaml
services:
  immich-ml:
    image: ghcr.io/immich-app/immich-machine-learning:release
    restart: unless-stopped
    mem_limit: 1500m
    memswap_limit: 2000m
```
If `immich-ml` spikes past its ceiling, only that single container gets killed (and cleanly restarted by Docker), leaving PostgreSQL and Nginx completely untouched!

### 2. Shield Your Database & SSH with `OOMScoreAdjust`
Use `oom_score_adj` (from `-1000` to `+1000`) to guide the kernel's hand:
* `-1000` — complete immunity from OOM Killer (reserve strictly for critical daemons like `sshd`).
* `-500` — strong protection for primary databases (`PostgreSQL`, `MariaDB`).
* `+500` — mark non-essential background workers as the first to go.

For any systemd service (e.g., `postgresql`):
```bash
sudo systemctl edit postgresql
```
Add:
```ini
[Service]
OOMScoreAdjust=-500
```
In `docker-compose.yml`, it's a single line:
```yaml
services:
  postgres:
    image: postgres:16-alpine
    oom_score_adj: -500
```

---

## 3-Minute Action Checklist

Never wake up to a mysterious `Exit Code 137` again:
1. Run `sudo dmesg -T | grep -i oom` to see if the kernel has already been quietly killing processes on your VPS.
2. Install **`systemd-zram-generator`** with **`zstd`** compression to instantly gain 2× effective RAM with zero SSD wear.
3. Add **`mem_limit`** to heavy Docker containers and **`oom_score_adj: -500`** to core databases.
4. Track RAM growth trends with a featherweight dashboard like [Beszel](/posts/beszel-lightweight-docker-monitoring-vps-en/) so memory leaks never catch you off guard!

*(Want more deep dives into mysterious Linux kernel behavior? Check out our guide on [Linux Zombie Processes & Ghost Servers](/posts/linux-zombie-processes-ghost-servers-halloween-guide-en/)!)* 🐧⚡
