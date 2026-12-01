---
title: "Blackout-Proof Homelab: Configuring NUT (Network UPS Tools) for TrueNAS & Proxmox"
date: 2026-12-01 14:05:00 +0200
categories: [homelab, devops]
tags: [nut, ups, proxmox, truenas, homelab, blackout, linux, zfs, monitoring, self-hosted]
image:
  path: /assets/img/posts/homelab-blackout-nut-ups-cover.jpg
  alt: Blackout-Proof Homelab - UPS Battery Backup and NUT Graceful Shutdown for TrueNAS and Proxmox VE
lang: en
hidden: true
alt_lang_url: /posts/homelab-blackout-nut-ups-truenas-proxmox-guide/
---

[🇺🇦 Читати цю статтю українською мовою](/posts/homelab-blackout-nut-ups-truenas-proxmox-guide/)

---

This is the third and final installment in our series on building a resilient, production-grade home server setup. In [Part 1](/posts/homelab-separation-truenas-proxmox-minipc-guide-en/), we decoupled **TrueNAS SCALE** storage from compute workloads on a 1-liter **Proxmox VE** mini-PC, and in [Part 2](/posts/proxmox-lxc-vs-vm-docker-quicksync-guide-en/), we cleanly split services across LXC containers and a dedicated Docker VM.

Yet there is one silent killer capable of wrecking even the cleanest homelab architecture in a split second: **an abrupt power blackout**.

While **ZFS** on TrueNAS uses Copy-on-Write (CoW) and is far more resilient than legacy filesystems, sudden power loss mid-write still puts Docker databases (`PostgreSQL`, `SQLite`, `MariaDB`), Immich/PhotoPrism indexes, and spinning hard drives at risk.

A standard UPS (Uninterruptible Power Supply) only buys you 20 to 40 minutes. Once the battery drains, your servers still hard-crash unless gracefully shut down first. That raises the essential engineering challenge: **how can a single UPS with one USB port automatically orchestrate clean shutdowns across multiple servers — both TrueNAS and Proxmox?**

The answer is **NUT (Network UPS Tools)**. Today, we will configure a smart **Staged Shutdown** workflow that dramatically extends network uptime, protects your ZFS pool, and fires instant alerts to Telegram or ntfy.

![NUT Master and Slave Architecture for Multiple Homelab Servers](/assets/img/posts/nut-ups-master-slave-architecture.jpg)
_Fig. 1. NUT (Network UPS Tools) architecture: a single USB cable from the UPS coordinates safe shutdowns across your entire LAN_

---

## 1. The Architectural Trick: Who Should Be the NUT Master?

NUT operates on a straightforward client-server model:
* **NUT Server (`Primary` / `Master`)** — the machine physically connected to the UPS via USB. It reads live battery telemetry and serves it over the LAN on `TCP port 3493`.
* **NUT Client (`Secondary` / `Slave`)** — every other machine powered by the same UPS that listens to status updates and shutdown orders from the Master.

Your first instinct might be plugging the UPS USB cable into **TrueNAS** because TrueNAS offers a built-in GUI toggle. **However, during prolonged blackouts, that is actually backwards!**

Compare the continuous power draw of our two-tier homelab:
* **TrueNAS desktop tower + 3–4 spinning HDDs:** draws **55–70W**.
* **Proxmox VE Mini-PC (AdGuard Home, Tailscale, monitoring):** draws just **8–12W**.

By making your **Proxmox Mini-PC the NUT Master** and setting **TrueNAS as a NUT Slave**, you unlock **Staged Shutdown**:

![Blackout Graceful Shutdown Timeline for TrueNAS and Proxmox](/assets/img/posts/homelab-blackout-shutdown-timeline.jpg)
_Fig. 2. Staged Shutdown timeline: the power-hungry TrueNAS shuts down after 5 minutes, leaving the remaining battery exclusively for your mini-PC and router_

1. **00:00 — Power Outage (`ONBATT`):** The UPS switches to battery; Proxmox dispatches an instant Telegram / ntfy alert.
2. **00:05 — TrueNAS Powers Off First:** If AC power does not return within 5 minutes (ruling out a brief grid flicker), **TrueNAS (Slave)** flushes its ZFS cache, parks drive heads, and shuts down cleanly. This immediately sheds **~80% of the UPS load**!
3. **00:05 → 01:30+ — Extended Core Uptime:** Your 10W Proxmox mini-PC and home router keep running effortlessly for an hour or two longer — preserving home DNS, internet access, and Tailscale VPN.
4. **20% Battery (`LOWBATT`):** Once battery charge reaches the safety threshold, Proxmox gracefully halts all VMs (via `qemu-guest-agent`) and LXC containers before powering itself off.

Zero corrupted databases, maximum battery efficiency!

---

## 2. Step 1: Configure NUT Master on the Proxmox VE Host

Plug the UPS USB cable (APC, Eaton, CyberPower, Powercom, etc.) into your Proxmox mini-PC, open the `pve` node **Shell**, and install NUT:

```bash
apt update && apt install -y nut nut-client nut-server
```

### Identify Your UPS Driver
Run the built-in USB scanner:

```bash
nut-scanner -U
```

For the vast majority of modern USB UPS units (APC Back-UPS/Smart-UPS, Eaton, CyberPower), you will see the **`usbhid-ups`** driver (budget models like certain Powercom/Mustek units may use `nutdrv_qx`). Example output:

```ini
[nutdev1]
        driver = "usbhid-ups"
        port = "auto"
        vendorid = "051D"
        productid = "0002"
        desc = "American Power Conversion Back-UPS"
```

### Configure the 5 Core Files in `/etc/nut/`

**1. `/etc/nut/nut.conf`** — enable network server mode:
```ini
MODE=netserver
```

**2. `/etc/nut/ups.conf`** — define your UPS and enforce safe shutdown thresholds (20% battery or 5 minutes remaining):
```ini
[myups]
    driver = usbhid-ups
    port = auto
    desc = "Homelab Main UPS"
    ignorelb
    override.battery.charge.low = 20
    override.battery.runtime.low = 300
```
*(The `ignorelb` directive tells NUT to trigger low-battery shutdown based on your clean `20%` / `300s` overrides rather than waiting for the UPS hardware's last-second 5% alarm.)*

**3. `/etc/nut/upsd.conf`** — listen on your LAN interface so TrueNAS can connect:
```ini
LISTEN 127.0.0.1 3493
LISTEN 0.0.0.0 3493
```
*(For tighter network scoping, replace `0.0.0.0` with your Proxmox host's static LAN IP, e.g., `LISTEN 192.168.50.10 3493`.)*

**4. `/etc/nut/upsd.users`** — create credentials for the local Master and remote TrueNAS Slave:
```ini
[upsadmin]
    password = SuperStrongMasterPass
    actions = SET
    instcmds = ALL
    upsmon primary

[truenas_slave]
    password = SuperStrongSlavePass
    upsmon secondary
```
*(Note: Modern NUT 2.8+ on Debian 12/13 prefers `primary` / `secondary`, while retaining compatibility with legacy `master` / `slave`.)*

**5. `/etc/nut/upsmon.conf`** — define monitoring, alert script hooks, and the shutdown command:
```ini
MONITOR myups@localhost 1 upsadmin SuperStrongMasterPass primary
MINSUPPLIES 1
SHUTDOWNCMD "/sbin/shutdown -h +0"
POLLFREQ 5
POLLFREQALERT 5
DEADTIME 15
POWERDOWNFLAG /etc/killpower

NOTIFYCMD /etc/nut/notify.sh
NOTIFYFLAG ONLINE   SYSLOG+WALL+EXEC
NOTIFYFLAG ONBATT   SYSLOG+WALL+EXEC
NOTIFYFLAG LOWBATT  SYSLOG+WALL+EXEC
NOTIFYFLAG FSD      SYSLOG+WALL+EXEC
NOTIFYFLAG COMMOK   SYSLOG+WALL+EXEC
NOTIFYFLAG COMMBAD  SYSLOG+WALL+EXEC
```

### Start Services and Verify Telemetry
Lock down permissions on configuration files and enable NUT daemons:

```bash
chown root:nut /etc/nut/*.conf /etc/nut/upsd.users
chmod 640 /etc/nut/*.conf /etc/nut/upsd.users

systemctl enable --now nut-driver.target nut-server nut-client
systemctl restart nut-server nut-client
```

Verify live communication with the UPS:
```bash
upsc myups@localhost
```

A healthy connection outputs real-time telemetry:
```text
battery.charge: 100
battery.charge.low: 20
battery.runtime: 2840
input.voltage: 228.0
ups.load: 14
ups.status: OL
```
Status **`OL`** means *Online* (wall power). During an outage, it flips to **`OB`** (*On Battery*), and at critical charge to **`OB LB`** (*On Battery + Low Battery*).

---

## 3. Step 2: Connect TrueNAS SCALE as a NUT Slave

Now configure **TrueNAS** to query Proxmox over your LAN and shut itself down cleanly **5 minutes** into an outage to conserve battery for your mini-PC.

In the TrueNAS SCALE GUI, navigate to **`System → Services → UPS`** (click the pencil icon) and enter:

* **UPS Mode:** `Slave`
* **Identifier:** `myups` *(must match the bracketed section name in `/etc/nut/ups.conf`!)*
* **Remote Host:** Your Proxmox LAN IP (e.g., `192.168.50.10`)
* **Remote Port:** `3493`
* **Shutdown Mode:** **`UPS goes on battery`** *(enables our staged shutdown timer!)*
* **Shutdown Timer:** **`300`** *(300 seconds = 5 minutes; brief power blips cancel the countdown automatically)*
* **Monitor User:** `truenas_slave`
* **Monitor Password:** `SuperStrongSlavePass`

Save settings, toggle **`Start Automatically`**, and start the `UPS` service.

Verify connectivity from the TrueNAS Shell:
```bash
upsc myups@192.168.50.10
```
If your battery metrics appear, TrueNAS is officially protected!

---

## 4. Step 3: Instant Telegram or ntfy Outage Alerts

If the power goes out while you are away from home, you want a push notification within two seconds. Building on [our Telegram & ntfy server alerts guide](/posts/server-alerts-telegram-ntfy-docker-en/), create `/etc/nut/notify.sh` on your Proxmox host:

```bash
cat << 'EOF' > /etc/nut/notify.sh
#!/bin/bash

UPS_NAME="myups@localhost"
CHARGE=$(upsc "$UPS_NAME" battery.charge 2>/dev/null || echo "N/A")
RUNTIME_SEC=$(upsc "$UPS_NAME" battery.runtime 2>/dev/null || echo "0")
RUNTIME_MIN=$((RUNTIME_SEC / 60))
LOAD=$(upsc "$UPS_NAME" ups.load 2>/dev/null || echo "N/A")

MESSAGE="⚡ Homelab UPS [$NOTIFYTYPE]
Event: $*
🔋 Battery: ${CHARGE}% (~${RUNTIME_MIN} min)
📊 Load: ${LOAD}%"

# Option 1: Send via ntfy (simplest)
# curl -s -H "Title: Proxmox UPS Alert" -H "Priority: high" -d "$MESSAGE" https://ntfy.sh/your-secret-topic

# Option 2: Send via Telegram Bot
BOT_TOKEN="YOUR_TELEGRAM_BOT_TOKEN"
CHAT_ID="YOUR_TELEGRAM_CHAT_ID"

curl -s -X POST "https://api.telegram.org/bot${BOT_TOKEN}/sendMessage" \
    -d chat_id="${CHAT_ID}" \
    -d text="${MESSAGE}" > /dev/null
EOF

chmod +x /etc/nut/notify.sh
chown root:nut /etc/nut/notify.sh
```

> [!IMPORTANT]
> Make sure your **home router** (and fiber ONT/modem!) is plugged into the same UPS or a dedicated 12V mini-UPS. Otherwise, Proxmox will trigger the alert script, only to fail sending it because your internet gateway lost power!

---

## 5. Real-World Blackout Gotchas (BIOS, Safe Testing & Portable Power Stations)

### 1. Smart BIOS Settings (`Restore on AC Power Loss`)
Configure how each server behaves once grid power returns:
* **Proxmox Mini-PC (`HP EliteDesk` / `Lenovo` / `Dell`):** Set BIOS `After Power Loss → Power On`. The moment power stabilizes, Proxmox boots automatically and launches `AdGuard Home` (`Order 1`), `Tailscale` (`Order 2`), and your Docker VM (`Order 3`).
* **TrueNAS with Mechanical HDDs:** If your local grid suffers frequent power flaps (turning back on for 3 minutes only to drop again), repeated spin-up cycles stress spinning drives. Consider setting TrueNAS BIOS to **`Stay Off`** and enabling **Wake-on-LAN (WoL)** instead — letting you wake your NAS in one click from Proxmox or over Tailscale once power is stable.

### 2. Testing Your Setup Without Yanking the Wall Plug
1. Verify alerts by briefly cutting AC input to the UPS for 20 seconds (confirming both `ONBATT` and `ONLINE` alerts arrive).
2. To run a full live-fire simulation of a critical low-battery shutdown (`Forced Shutdown`), run on Proxmox:
   ```bash
   upsmon -c fsd
   ```
   NUT broadcasts a forced shutdown event to all connected clients and executes a clean end-to-end power-off sequence.

### 3. What About EcoFlow / Bluetti Portable Power Stations?
**LiFePO4** power stations are phenomenal for surviving multi-hour blackouts, but nearly all of them **lack standard USB HID support for NUT**.
* If you chain **Portable Power Station (AC) → Classic USB UPS → Servers**, the power station carries the load for hours; once it depletes, the classic UPS seamlessly catches the load and triggers NUT to shut down TrueNAS and Proxmox cleanly!
* For **EcoFlow** units, community Home Assistant / MQTT API integrations can also monitor battery percentage over Wi-Fi and fire SSH shutdown scripts — though a local USB UPS with NUT remains the gold standard since it requires zero cloud connectivity.

---

## Wrapping Up

With NUT in place, your homelab operates as a cohesive, resilient engineering platform:
1. **Compute is decoupled from storage** — TrueNAS protects your ZFS arrays while a 10W Proxmox mini-PC keeps core services running 24/7.
2. **Workloads are right-sized** — AdGuard runs in a lean 60 MB LXC, Docker lives in a rock-solid VM, and media leverages QuickSync.
3. **Power outages are handled automatically** — the heavy NAS parks safely after 5 minutes, core networking stays alive as long as possible, and everything shuts down cleanly before the battery hits zero.

Wishing you a calm winter, steady uptime, and zero corrupted databases! ⚡
