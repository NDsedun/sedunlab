---
title: "Friday Weekend Project: 7 Lightweight Self-Hosted Docker Apps You Can Deploy in 5 Minutes"
date: 2026-12-04 14:35:00 +0200
categories: [homelab, docker]
tags: [docker, self-hosted, homelab, docker-compose, productivity, stirling-pdf, karakeep, it-tools, actual-budget, memos]
image:
  path: /assets/img/posts/weekend-docker-selfhosted-apps-cover.jpg
  alt: Friday Homelab Upgrade - 7 lightweight self-hosted Docker services for everyday productivity on a mini-PC
lang: en
hidden: true
alt_lang_url: /posts/7-lightweight-self-hosted-docker-apps-weekend-guide/
---

[🇺🇦 Читати цю статтю українською мовою](/posts/7-lightweight-self-hosted-docker-apps-weekend-guide/)

---

Friday is a terrible day for risky production deployments, yet it is the **absolute best day** to pour a cup of coffee or tea, open your home mini-PC (or budget VPS) terminal, and spin up a few brilliant utilities that genuinely make daily life easier starting Monday morning.

After finishing the core homelab baseline (AdGuard, Nginx Proxy Manager, monitoring, media server), almost everyone hits that pleasant plateau: *"Everything is purring along, I still have gigabytes of free RAM — what fun, genuinely useful containers can I deploy in five minutes without falling down a three-hour configuration rabbit hole?"*

I curated **7 lightweight, modern self-hosted Docker apps** that deploy in minutes, barely scratch your hardware (the entire stack combined uses under 750 MB of RAM!), and effortlessly replace pricey cloud subscriptions and ad-riddled web converters.

![Overview of 7 lightweight self-hosted Docker apps and their RAM footprint](/assets/img/posts/7-selfhosted-docker-apps-overview-map.jpg)
_Fig. 1. Weekend homelab stack overview: 7 practical Docker containers with a minimal memory footprint_

---

## 1. IT-Tools — The Developer's Swiss Army Knife (~15 MB RAM)

How many times a week do you need to inspect a **JWT token**, decode **Base64**, calculate an **IPv4 subnet**, generate a **UUID or strong password**, format **JSON/YAML**, or test a **Cron expression**? And every time, you end up pasting sensitive work snippets into a random ad-packed website?

**IT-Tools** packs over 100 instant developer and sysadmin utilities into a blazing-fast web UI. Everything runs client-side in your browser with zero external requests, while the container itself sips ~15 MB of RAM (essentially static assets on Nginx).

```yaml
services:
  it-tools:
    image: ghcr.io/corentinth/it-tools:latest
    container_name: it-tools
    restart: unless-stopped
    ports:
      - "8085:80"
```

* **Best for:** anyone who touches code, servers, or networking. Bookmark it once and never Google "json formatter online" again.

---

## 2. Stirling-PDF — Private All-in-One PDF Suite (~250 MB RAM)

Need to merge passport scans, compress a contract, split out a page, apply a signature, or run OCR on a photographed document? Uploading private documents to free websites like iLovePDF is a privacy nightmare.

**Stirling-PDF** gives you a self-hosted web equivalent of Adobe Acrobat Pro with dozens of operations (merge, split, compress, OCR, Word/image conversion, password protection). Every document stays strictly inside your LAN and is purged immediately after download.

```yaml
services:
  stirling-pdf:
    image: stirlingtools/stirling-pdf:latest
    container_name: stirling-pdf
    restart: unless-stopped
    ports:
      - "8086:8080"
    environment:
      - DOCKER_ENABLE_SECURITY=false
      - LANGS=en_US,uk_UA
    volumes:
      - ./stirling/tessdata:/usr/share/tessdata
      - ./stirling/configs:/configs
```

> [!TIP]
> Watch out for outdated tutorials referencing the deprecated `frooodle/s-pdf` image — the official active image is **`stirlingtools/stirling-pdf:latest`**.

---

## 3. Karakeep (formerly Hoarder) — AI-Powered Smart Bookmarks (~180 MB RAM)

One of the hottest breakout self-hosted apps right now! If your current bookmarking workflow is dumping links, GitHub repos, and recipes into Telegram "Saved Messages" never to be found again, **Karakeep** (previously known as *Hoarder*) will completely transform how you save information.

What makes it shine:
* Captures links, quick notes, images, and **full offline web archives** (so dead links never destroy your saved articles).
* Includes polished native iOS/Android apps and browser extensions.
* **Killer feature:** automatically tags and summarizes every bookmark via OpenAI API **or your own [local Ollama instance](/posts/local-ai-ollama-open-webui-docker-en/)**!

```yaml
services:
  karakeep:
    image: ghcr.io/karakeep-app/karakeep:release
    container_name: karakeep
    restart: unless-stopped
    ports:
      - "3000:3000"
    volumes:
      - ./karakeep/data:/data
    environment:
      - MEILI_ADDR=http://meilisearch:7700
      - BROWSER_WEB_URL=http://chrome:9222
      - DATA_DIR=/data
      - NEXTAUTH_SECRET=Generate_with_openssl_rand_base64_36
      - MEILI_MASTER_KEY=Generate_meilisearch_master_key
      - NEXTAUTH_URL=http://localhost:3000
      # Optional — 100% free local AI tagging:
      # - OLLAMA_BASE_URL=http://YOUR_OLLAMA_IP:11434
      # - INFERENCE_TEXT_MODEL=llama3.2
    depends_on:
      - meilisearch
      - chrome

  chrome:
    image: gcr.io/zenika-hub/alpine-chrome:123
    restart: unless-stopped
    command:
      - --no-sandbox
      - --disable-gpu
      - --disable-dev-shm-usage
      - --remote-debugging-address=0.0.0.0
      - --remote-debugging-port=9222
      - --hide-scrollbars

  meilisearch:
    image: getmeili/meilisearch:v1.15.0
    restart: unless-stopped
    environment:
      - MEILI_NO_ANALYTICS=true
      - MEILI_MASTER_KEY=Generate_meilisearch_master_key
    volumes:
      - ./karakeep/meili:/meili_data
```

---

## 4. PairDrop — Local AirDrop Across Android, Windows, iOS & Linux (~40 MB RAM)

Want to send a 2 GB video from an iPhone to a Windows desktop or photos from Android to a MacBook without cables, Telegram compression, or cloud uploads? **PairDrop** uses WebRTC directly over your local Wi-Fi at full router speed.

Just open your local PairDrop URL on both devices — they discover each other instantly, and files stream peer-to-peer without even touching your server's disk.

```yaml
services:
  pairdrop:
    image: lscr.io/linuxserver/pairdrop:latest
    container_name: pairdrop
    restart: unless-stopped
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Kyiv
    ports:
      - "3005:3000"
```

---

## 5. Memos — Lightning-Fast Private Micro-Notes (~35 MB RAM)

Obsidian is unbeatable for structured long-term knowledge, yet sometimes you just want to fire off a quick thought, a handy Linux one-liner, or a receipt snapshot into a chronological stream — like a private Twitter/X built strictly for yourself.

**Memos** is written in Go, stores everything cleanly in SQLite, supports Markdown, hashtags, and diagrams, and ships with a clean API (perfect for quick capture via Telegram bots or Apple Shortcuts).

```yaml
services:
  memos:
    image: neosmemo/memos:stable
    container_name: memos
    restart: unless-stopped
    ports:
      - "5230:5230"
    volumes:
      - ./memos:/var/opt/memos
```

---

## 6. Speedtest Tracker — 24/7 Honest ISP Monitoring (~120 MB RAM)

Does your ISP promise gigabit fiber, yet Friday night YouTube streams start buffering? **Speedtest Tracker** automatically runs scheduled speed tests (e.g., every 4 hours), plots clean Download / Upload / Ping / Jitter history charts, and fires alerts whenever speeds dip below your threshold.

Next time you call ISP support, you have a month of timestamped telemetry ready to share!

```yaml
services:
  speedtest-tracker:
    image: lscr.io/linuxserver/speedtest-tracker:latest
    container_name: speedtest-tracker
    restart: unless-stopped
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Kyiv
      - APP_KEY=base64:Generate_with_openssl_rand_base64_32
      - DB_CONNECTION=sqlite
      - SPEEDTEST_SCHEDULE=0 */4 * * *
    volumes:
      - ./speedtest:/config
    ports:
      - "8087:80"
```

*(Tip: resist setting an aggressive 15-minute schedule — running once every 3–4 hours paints an accurate trend without saturating your home bandwidth).*

---

## 7. Actual Budget — Local-First Personal Finance (~60 MB RAM)

Commercial **YNAB (You Need A Budget)** now costs over $109/year. **Actual Budget** is a remarkably polished open-source replacement featuring envelope budgeting, multi-currency support, net-worth charts, end-to-end encryption, and instant sync across desktop and mobile.

```yaml
services:
  actual-budget:
    image: actualbudget/actual-server:latest
    container_name: actual-budget
    restart: unless-stopped
    ports:
      - "5006:5006"
    volumes:
      - ./actual-data:/data
```

> [!IMPORTANT]
> **HTTPS requirement for Actual Budget:** Because the web client uses `SharedArrayBuffer`, browsers require **HTTPS** when accessing it from any host other than `localhost`. Place it cleanly behind your reverse proxy — check out our step-by-step guides on [local domains with AdGuard + Nginx Proxy Manager](/posts/local-domains-adguard-nginx-proxy-en/) and [free Let's Encrypt wildcard certificates via DNS Challenge](/posts/secure-local-domains-letsencrypt-dns-challenge-en/).

---

## What Does This Weekend Stack Actually Replace?

Look at how many paid subscriptions and ad-heavy web utilities you can retire in a single relaxed Friday evening:

![Cloud Subscriptions vs Self-Hosted Docker Alternatives](/assets/img/posts/selfhosted-cloud-alternatives-comparison.jpg)
_Fig. 2. Cloud services versus your self-hosted Docker stack: lower monthly bills and 100% data ownership_

---

## Wrapping Up

Combined, all 7 containers:
* Consume **under 750 MB of RAM** — easily fitting onto a €4 VPS or alongside your main stack inside your [Proxmox Docker VM](/posts/proxmox-lxc-vs-vm-docker-quicksync-guide-en/).
* Spin up via copy-paste `docker compose up -d` in the time it takes to finish a mug of coffee.
* Deliver genuine everyday utility right away — from instant LAN transfers with PairDrop and private PDF merging to AI-tagged bookmarks in Karakeep.

Have an awesome Friday and a relaxing weekend with zero emergency production reboots! ☕🐳
