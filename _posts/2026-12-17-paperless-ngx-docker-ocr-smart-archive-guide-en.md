---
title: "Paperless-ngx + Multi-Language OCR in Docker: Turning Receipts, Warranties & PDF Chaos into a Smart Home Archive"
date: 2026-12-17 18:20:00 +0200
categories: [homelab, docker]
tags: [paperless-ngx, docker, ocr, self-hosted, homelab, productivity, docker-compose, postgres, backup, ollama]
image:
  path: /assets/img/posts/paperless-ngx-docker-ocr-cover.jpg
  alt: Paperless-ngx in Docker with OCR - Turning paper receipts and PDFs into a smart searchable digital archive
lang: en
hidden: true
alt_lang_url: /posts/paperless-ngx-docker-ocr-smart-archive-guide/
---

[🇺🇦 Читати цю статтю українською мовою](/posts/paperless-ngx-docker-ocr-smart-archive-guide/)

---

Right alongside [Immich](/posts/immich-selfhosted-google-photos-homelab-en/) (for photos) and [Vaultwarden](/posts/vaultwarden-bitwarden-docker-ssl-backups-en/) (for passwords), there is a third undisputed "killer app" in the self-hosting world that immediately makes you wonder how you ever lived without it: **Paperless-ngx**.

Remember the last time an SSD or appliance failed under warranty and you spent 40 minutes tearing through a drawer of faded thermal receipts? Or frantically hunting for a tax form, utility bill, or rental contract from three years ago?

**Paperless-ngx** ends paper chaos for good: snap a receipt on your phone (or drop a PDF into a folder / email rule), and your server automatically extracts every word via **Tesseract OCR** (including multi-language packs like `eng+ukr` or `eng+deu`), applies tags, dates, and correspondents, and archives a **searchable PDF/A**. Finding any receipt by serial number or item name now takes **0.2 seconds**!

![Paperless-ngx Pipeline: From Paper Chaos to Instant Search](/assets/img/posts/paperless-ngx-ocr-pipeline-diagram.jpg)
_Fig. 1. The Paperless-ngx pipeline: effortless document capture, multi-language Tesseract OCR, smart auto-tagging, and instant full-text search_

---

## 1. Paperless-ngx Docker Architecture

Under the hood, Paperless-ngx is a mature, modular stack that fits effortlessly inside [Dockge on your homelab mini-PC](/posts/homelab-migration-truenas-to-proxmox-dockge-part-1-en/) or any VPS with 2+ GB RAM:

![Paperless-ngx Docker Compose Architecture](/assets/img/posts/paperless-ngx-docker-stack-architecture.jpg)
_Fig. 2. Container architecture: Paperless-ngx web + OCR worker backed by PostgreSQL 16, Redis 7, and optional Gotenberg + Apache Tika for Office files_

* **`paperless-ngx`** — Web UI (`:8000`) plus background Tesseract OCR and ML worker.
* **`PostgreSQL 16`** — Reliable metadata database and blazing-fast full-text search index.
* **`Redis 7`** — Async task queue so dropping 50 scans at once never stalls the UI.
* **`Gotenberg + Apache Tika` (optional)** — Automatically converts `.docx`, `.xlsx`, `.odt`, and `.eml` files into archival PDFs.

---

## 2. Production `docker-compose.yml` with Multi-Language OCR

Create `/opt/stacks/paperless` (or a new stack in Dockge) and save this clean, production-ready `compose.yaml`. Pay special attention to **`PAPERLESS_OCR_LANGUAGES`** and **`PAPERLESS_OCR_LANGUAGE`** — this is where most first-time installs trip up!

```yaml
services:
  broker:
    image: docker.io/library/redis:7-alpine
    container_name: paperless-redis
    restart: unless-stopped
    volumes:
      - ./redisdata:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  db:
    image: docker.io/library/postgres:16-alpine
    container_name: paperless-db
    restart: unless-stopped
    volumes:
      - ./pgdata:/var/lib/postgresql/data
    environment:
      POSTGRES_DB: paperless
      POSTGRES_USER: paperless
      POSTGRES_PASSWORD: ChangeMe_Strong_DB_Password
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U paperless -d paperless"]
      interval: 10s
      timeout: 5s
      retries: 5

  webserver:
    image: ghcr.io/paperless-ngx/paperless-ngx:latest
    container_name: paperless-ngx
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
      broker:
        condition: service_healthy
    ports:
      # Bind locally (or remove ports: entirely behind Nginx Proxy Manager!)
      - "127.0.0.1:8000:8000"
    volumes:
      - ./data:/usr/src/paperless/data
      - ./media:/usr/src/paperless/media
      - ./export:/usr/src/paperless/export
      - ./consume:/usr/src/paperless/consume
    environment:
      # --- Database & Broker ---
      PAPERLESS_REDIS: redis://broker:6379
      PAPERLESS_DBHOST: db
      PAPERLESS_DBNAME: paperless
      PAPERLESS_DBUSER: paperless
      PAPERLESS_DBPASS: ChangeMe_Strong_DB_Password

      # --- URL & Security ---
      # Must match your HTTPS reverse proxy URL or Django will reject logins with CSRF errors!
      PAPERLESS_URL: https://docs.home.example.com
      PAPERLESS_SECRET_KEY: Generate_with_openssl_rand_base64_48
      PAPERLESS_TIME_ZONE: Europe/Kyiv
      PAPERLESS_ADMIN_USER: admin
      PAPERLESS_ADMIN_PASSWORD: Temporary_Admin_Password

      # --- Multi-Language OCR Setup ---
      # Installs extra Tesseract packs on startup (space-separated, e.g., ukr deu fra; 'eng' is built-in)
      PAPERLESS_OCR_LANGUAGES: ukr
      # Combined OCR recognition for bilingual invoices, receipts & contracts
      PAPERLESS_OCR_LANGUAGE: eng+ukr
      # Skip re-OCR on digitally generated PDFs that already have embedded text (saves CPU!)
      PAPERLESS_OCR_MODE: skip
```

> [!IMPORTANT]
> **The #1 Rookie CSRF Gotcha (`PAPERLESS_URL`):** If you serve Paperless-ngx behind [Nginx Proxy Manager](/posts/local-domains-adguard-nginx-proxy-en/) at `https://docs.home.example.com` without setting `PAPERLESS_URL`, Django blocks logins with **`CSRF verification failed`**. Always set it upfront!

Launch the stack:
```bash
docker compose up -d
```
On first boot, the container installs extra Tesseract language packs (~30 seconds), runs database migrations, and creates your `admin` account automatically.

---

## 3. Effortless 3-Second Document Capture (Zero Friction)

The reason Paperless-ngx actually sticks in real life is **frictionless ingestion**:

### 1. Mobile Scanner — Right at the Checkout Counter
Install the free open-source **Paperless Mobile** app (Android / iOS) or **QuickScan** (iOS).
* Point your camera at a receipt or warranty card → auto-crop, perspective fix, and one-tap upload straight into your homelab (over local Wi-Fi or [NetBird / Tailscale](/posts/netbird-vs-tailscale-headscale-self-hosted-vpn-guide-en/)!).
* Thermal receipts that fade to blank white paper in six months are now preserved forever and searchable by every line item.

### 2. Automated Email / IMAP Ingestion
Under **`Mail → Mail Accounts & Rules`**, connect your email inbox (e.g., via App Password) and configure an automatic rule:
* Poll a dedicated **`Receipts`** folder/label every 10 minutes;
* Pull all PDF attachments (utility bills, ISP invoices, train tickets, VPS receipts);
* Auto-apply a `Finance` tag and mark the message as processed!

### 3. The `consume/` Dropzone Folder
Drop any file into the shared `./consume` folder (via SMB/NFS from your desktop or a network scanner), and within 5 seconds it disappears into your archive fully OCR'd and indexed.

---

## 4. Smart Auto-Tagging: Built-In ML + 2026 Local AI (`Paperless-AI` + Ollama)

Paperless-ngx ships with a built-in lightweight machine learning classifier (`Auto`): once you tag your first 15–20 documents with correspondents and tags (*Utilities*, *Taxes*, *Medical*, *Hardware*), it begins **predicting and assigning metadata automatically**.

Want next-level 2026 automation? Pair Paperless-ngx with **Paperless-AI** (`clusterzx/paperless-ai`) connected to your [local Ollama instance](/posts/local-ai-ollama-open-webui-docker-en/) (such as `llama3.2` or `qwen2.5`). Without leaking a single private contract to external clouds, your local LLM reads every incoming document and generates clean, human-readable titles, tags, and summaries!

---

## 5. Bulletproof Backups with `document_exporter`

Personal documents aren't movies you can redownload. Paperless-ngx includes a brilliant built-in export tool — **`document_exporter`** — that outputs a clean, self-contained backup (originals + archival PDFs + `manifest.json` metadata) restorable onto any fresh machine in minutes:

```bash
docker compose exec -T webserver document_exporter ../export --delete --zip
```

Schedule this single line via nightly `cron` and mirror `./export` straight to TrueNAS or encrypted offsite backups!

---

## Wrapping Up

**Paperless-ngx** is one of those rare self-hosted apps that pays back your entire homelab investment in pure peace of mind within its first month:
* Multi-language OCR (`eng+ukr`, `deu`, etc.) out of the box.
* Runs comfortably on ~300–450 MB RAM at idle with zero cloud subscription fees.
* Turns drawers of loose paper into an encrypted, instant-search digital vault.

If you have five spare minutes tonight, spin up Paperless-ngx and scan your first five warranty receipts — future you will be seriously grateful! 📄🔍
