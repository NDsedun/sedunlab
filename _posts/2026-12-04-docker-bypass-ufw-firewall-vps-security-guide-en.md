---
title: "Why UFW Silently Fails to Block Docker Ports on Your VPS — Run This 30-Second Security Check"
date: 2026-12-04 15:15:00 +0200
categories: [security, docker]
tags: [docker, ufw, firewall, iptables, vps, security, linux, devops, self-hosted, networking]
image:
  path: /assets/img/posts/docker-ufw-firewall-bypass-cover.jpg
  alt: Docker and UFW Security on Linux VPS - How published container ports bypass the host firewall via iptables
lang: en
hidden: true
alt_lang_url: /posts/docker-bypass-ufw-firewall-vps-security-guide/
---

[🇺🇦 Читати цю статтю українською мовою](/posts/docker-bypass-ufw-firewall-vps-security-guide/)

---

Picture a classic Friday afternoon. You just deployed a fresh stack on your cloud VPS — maybe PostgreSQL, Redis, Portainer, or a couple of tools from [our Friday weekend Docker apps roundup](/posts/7-lightweight-self-hosted-docker-apps-weekend-guide-en/). Being a responsible engineer, you already followed our [fresh VPS security checklist](/posts/fresh-vps-initial-setup-security-checklist-en/) and locked down **UFW**:

```bash
sudo ufw default deny incoming
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

You check `sudo ufw status` — spotless! Only SSH, HTTP, and HTTPS are allowed. You close your laptop for the weekend confident that port `5432` (PostgreSQL) or `8085` (your private dashboard) is sealed off from the public internet.

**In reality, they are wide open to the entire world.** Shodan and Censys bots probably scanned them within three minutes of `docker compose up -d`.

This is one of the most infamous — yet still surprisingly common — security traps in the Linux and DevOps world. Let's run a 30-second audit on your server, unpack why UFW misses Docker ports, and lock down the gap permanently.

---

## 1. The 30-Second Friday Audit: Check Your VPS Right Now

Before diving into Linux networking internals, SSH into your public server and run one quick command:

```bash
docker ps --format "table {{.Names}}\t{{.Ports}}"
```

Inspect the **`PORTS`** column closely:
* If you see **`0.0.0.0:5432->5432/tcp`** or **`:::8080->80/tcp`** — **red alert!** That container is accepting inbound traffic from anywhere on the internet, **completely bypassing your `UFW` rules**.
* If you see **`127.0.0.1:5432->5432/tcp`** or an empty column (communicating strictly over internal Docker networks) — you are safe!

To see it firsthand, probe that port from your laptop (not from inside the VPS itself):

```bash
nc -zv -w 3 YOUR_VPS_IP 5432
```

If it prints `succeeded!` (or `open`) even though `ufw status` never allowed port `5432`, you just caught Docker sneaking past your firewall.

---

## 2. Why Does This Happen? Inside Linux Netfilter

This isn't a bug in UFW — it is an architectural collision between two tools managing the same Linux kernel subsystem (**Netfilter / `iptables`**).

When you add rules in `UFW`, they primarily populate the **`INPUT`** chain — the path the kernel inspects for packets destined directly for the host OS (like SSH or a host-installed Nginx).

When you publish a port in Docker (`ports: - "5432:5432"`), however, the Docker daemon inserts rules earlier in the pipeline:

![Linux Netfilter packet flow: why Docker bypasses the UFW INPUT firewall via FORWARD](/assets/img/posts/docker-ufw-iptables-bypass-diagram.jpg)
_Fig. 1. Linux kernel packet flow: UFW guards the INPUT chain, while Docker DNAT routes container traffic straight through PREROUTING → FORWARD_

1. An external packet arrives at port `5432` on your VPS and hits the `nat` table's **`PREROUTING`** chain first.
2. Docker's `DNAT` rule rewrites the destination IP on the fly to the container's private bridge IP (e.g., `172.18.0.4:5432`).
3. Because the packet is now destined for a separate network (`docker0` / bridge) rather than the host itself, the Linux kernel **completely skips the `INPUT` chain** and routes it through the **`FORWARD`** chain instead.
4. Inside **`FORWARD`**, Docker has already placed its own `DOCKER` chain with an **`ACCEPT`** rule *above* UFW's default rules.

Result: UFW diligently locks the front door (`INPUT`), while Docker ushers everyone straight through the side entrance (`FORWARD`).

---

## 3. The Bad Advice You Should Never Follow

Search old forum threads and you will inevitably find a tempting one-line "fix": adding `"iptables": false` to `/etc/docker/daemon.json`.

**Never do this on a production VPS!**  
Disabling Docker's `iptables` management does stop the UFW bypass, but it simultaneously:
* breaks outbound internet access from inside your containers (no `MASQUERADE` / NAT);
* disrupts routing and isolation across custom Docker bridge networks;
* forces you to hand-craft fragile firewall rules every time your stack changes.

Instead, there are **three clean, production-grade ways** to fix this properly.

![3 clean ways to fix Docker and UFW security](/assets/img/posts/docker-ufw-3-fixes-comparison.jpg)
_Fig. 2. Three proven ways to secure Docker alongside UFW: localhost binding, internal Docker networks, and the DOCKER-USER chain_

---

## 4. Option 1 (Easiest): Always Bind Ports to `127.0.0.1`

If your reverse proxy (Nginx, Caddy, Traefik) runs directly on the host — or you only access an admin UI over an SSH tunnel — **explicitly prefix every port mapping with `127.0.0.1`** in `docker-compose.yml`:

```yaml
services:
  postgres:
    image: postgres:16-alpine
    restart: unless-stopped
    ports:
      # ❌ INSECURE (binds 0.0.0.0 — exposed to the internet!):
      # - "5432:5432"

      # ✅ SECURE (reachable only from the VPS itself):
      - "127.0.0.1:5432:5432"
```

The exact same trick works for VPN interfaces: if you run [Tailscale](/posts/tailscale-in-homelab-en/) or WireGuard with private IP `100.64.10.5`, bind admin ports strictly to that IP (`100.64.10.5:8085:80`) so they are reachable exclusively over your private mesh VPN!

---

## 5. Option 2 (Cleanest): Drop the `ports:` Section Entirely

If your reverse proxy (Nginx Proxy Manager, Caddy, Traefik) **also runs inside Docker**, your backend apps and databases **do not need a `ports:` mapping at all!**

Connect the proxy and application containers on a shared Docker network instead:

```yaml
services:
  app:
    image: ghcr.io/corentinth/it-tools:latest
    restart: unless-stopped
    # No ports: section — zero host sockets exposed!
    networks:
      - proxy_net

  db:
    image: postgres:16-alpine
    restart: unless-stopped
    networks:
      - internal_db_net

networks:
  proxy_net:
    external: true
  internal_db_net:
    internal: true
```

Notice **`internal: true`** on the database network: not only is `db` unreachable from the internet, it cannot even initiate outbound connections! Only ports `80` and `443` of your reverse proxy remain public — ideally guarded by [CrowdSec](/posts/crowdsec-vps-collaborative-security-guide-en/).

---

## 6. Option 3 (Granular Firewall Control): Use the `DOCKER-USER` Chain

What if a container genuinely needs external access, **but strictly from allowlisted IP addresses** (such as an office VPN or a secondary server)?

Docker officially reserves the **`DOCKER-USER`** chain for administrator firewall rules. Packets hit `DOCKER-USER` **before** any Docker-managed rules, and Docker guarantees it will never overwrite your rules across restarts.

Assuming your public network interface is `eth0` (check via `ip route show default`), you can lock down external access to containers like this:

```bash
# 1. Keep return traffic working for outbound container connections
sudo iptables -I DOCKER-USER 1 -i eth0 -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# 2. Allow port 5432 strictly from your trusted IP address
sudo iptables -I DOCKER-USER 2 -i eth0 -s 203.0.113.10 -p tcp --dport 5432 -j ACCEPT

# 3. Drop all other unsolicited external traffic headed to Docker containers
sudo iptables -A DOCKER-USER -i eth0 -j DROP
```

> [!TIP]
> To manage `DOCKER-USER` rules effortlessly using native `ufw` syntax that persists cleanly across reboots, the DevOps community widely relies on **[ufw-docker](https://github.com/chaifeng/ufw-docker)**. Once configured in `/etc/ufw/after.rules`, you can allow specific container ports cleanly via commands like `ufw-docker allow <container> 80/tcp` or `ufw route allow proto tcp from <IP> to any port 5432`.

---

## Quick 2-Minute Pre-Weekend Checklist

1. Run `docker ps --format "table {{.Names}}\t{{.Ports}}"` on every public VPS you manage.
2. Convert any unintentional `0.0.0.0:...` bindings to **`127.0.0.1:PORT:PORT`**, or remove `ports:` completely behind a Docker reverse proxy network.
3. Verify ports are unreachable externally using `nc -zv <IP> <PORT>`.
4. Keep **CrowdSec** watching your public `80/443` entrypoint to drop automated scanners in real time.

Now UFW and Docker are finally playing on the same team. Have a peaceful Friday and a secure weekend! 🛡️🐳
