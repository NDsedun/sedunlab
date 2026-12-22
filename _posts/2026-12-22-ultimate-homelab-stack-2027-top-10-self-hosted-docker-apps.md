---
title: "Ідеальний Homelab 2027: 10 найкращих Self-Hosted сервісів у Docker на міні-ПК (повна карта стеку на свята)"
date: 2026-12-22 15:30:00 +0200
categories: [homelab, docker]
tags: [homelab, self-hosted, docker, proxmox, minipc, immich, vaultwarden, jellyfin, paperless-ngx, netbird]
image:
  path: /assets/img/posts/ultimate-homelab-stack-2027-cover.jpg
  alt: Ідеальний Homelab 2027 — 10 найкращих self-hosted Docker-сервісів на компактному міні-ПК та NAS
alt_lang_url: /posts/ultimate-homelab-stack-2027-top-10-self-hosted-docker-apps-en/
---

[🇬🇧 Read this article in English](/posts/ultimate-homelab-stack-2027-top-10-self-hosted-docker-apps-en/)

---

Кінець грудня — найкращий час у році для домашньої лабораторії. На святах нарешті з'являється кілька спокійних вечорів, хтось щойно розпакував компактний 1-літровий міні-ПК (на кшталт **HP EliteDesk 800 G4** чи **Intel N100**), а підписки на хмарні сховища, стримінги та парольні менеджери знову непомітно підросли в ціні.

За останній рік на нашому блозі ми перепробували десятки інструментів, пройшли через повну міграцію з TrueNAS на Proxmox і відфільтрували те, що справді працює стабільно щодня, а не просто «гарно виглядає на скриншотах».

У цьому святковому підсумковому путівнику зібрана **повна карта ідеального Homelab на 2027 рік** — 10 перевірених self-hosted сервісів у Docker та LXC, які поміщаються на один 10-ватний міні-ПК (у парі з NAS для великих файлів) і дають вам 100% цифровий суверенітет.

![Карта ідеального стеку Homelab 2027: 10 найкращих self-hosted додатків](/assets/img/posts/ultimate-homelab-2027-architecture-map.jpg)
_Мал. 1. П'ять рівнів сучасного Homelab 2027: мережа, віртуалізація, особиста хмара, домашній кінотеатр, моніторинг та локальний ШІ_

---

## Фундамент заліза: на чому це все запускати у 2027 році?

Золотий стандарт домашнього сервера сьогодні — **розділення ролей** (детальніше у нашому [архітектурному аудиті](/posts/homelab-separation-truenas-proxmox-minipc-guide/) та [звіті про реальну міграцію](/posts/homelab-migration-truenas-to-proxmox-dockge-part-1/)):
* **1-літровий міні-ПК (`i5-8500` / `Intel N100`, 16 GB RAM, 512 GB NVMe)** із **Proxmox VE 9** — бере всього ~10 Вт у простої, має апаратний **Intel QuickSync** і тримає всі 24/7 сервіси.
* **Файлове сховище (TrueNAS SCALE або окремий NAS)** — спокійно зберігає терабайти фото, фільмів і нічних бекапів на ZFS-масиві.
* **ДБЖ + NUT** — для автоматичного безпечного вимкнення під час зимових блекаутів ([покроковий гайд по NUT](/posts/homelab-blackout-nut-ups-truenas-proxmox-guide/)).

---

## Рівень 1: Мережа, локальні домени та Zero-Trust доступ

### 1. AdGuard Home + Nginx Proxy Manager
Перший крок, який перетворює набір дивних адрес `192.168.50.222:8096` на акуратні домени з зеленим замком HTTPS (`jellyfin.home.example.com`, `photos.home.example.com`) і блокує рекламу та трекери на всіх пристроях у квартирі — включно зі смарт-ТВ.
* **Де тримати:** `AdGuard Home` ідеально живе в окремому [Unprivileged LXC на ~60 МБ RAM](/posts/proxmox-lxc-vs-vm-docker-quicksync-guide/), а `Nginx Proxy Manager` — у Docker.
* **Повний гайд:** [Локальні домени через AdGuard + Nginx Proxy Manager](/posts/local-domains-adguard-nginx-proxy/) та [безкоштовні wildcard SSL-сертифікати Let's Encrypt через DNS Challenge](/posts/secure-local-domains-letsencrypt-dns-challenge/).

### 2. NetBird (або Tailscale) — Zero-Trust VPN без відкритих портів
Забудьте про небезпечний проброс портів на роутері. Сучасна mesh-мережа на базі WireGuard дає миттєвий доступ до всього Homelab із телефону в будь-якій точці світу — навіть за провайдерським CGNAT.
* Якщо хочеться «поставити за хвилину без власного VPS» — обирайте [Tailscale](/posts/tailscale-in-homelab/).
* Якщо потрібен **100% open-source** зі своїм Control Plane в одному контейнері `netbird-server` і постквантовим захистом Rosenpass — дивіться [свіжий гайд по NetBird проти Tailscale](/posts/netbird-vs-tailscale-headscale-self-hosted-vpn-guide/).

---

## Рівень 2: Керування Docker та автоматичні оновлення

### 3. Dockge + WUD (What's Up Docker)
У 2026–2027 роках дедалі більше власників Homelab відмовляються від важкого Portainer на користь **Dockge** (від творця Uptime Kuma). Усі ваші `compose.yaml` залишаються чистими файлами в `/opt/stacks/`, а Dockge дає реактивний вебінтерфейс із логами та оновленням в один клік. А в парі з **WUD (`getwud/wud`)** ви щоранку бачите, для яких контейнерів вийшли нові версії образів.
* **Повний гайд:** [Розгортання Dockge + WUD у міграції на Proxmox VE 9](/posts/homelab-migration-truenas-to-proxmox-dockge-part-1/) *(плюс корисна звичка — [безпека портів Docker + UFW](/posts/docker-bypass-ufw-firewall-vps-security-guide/) та [очищення `/var/lib/docker/overlay2`](/posts/docker-disk-cleanup-overlay2-storage-guide/))*.

---

## Рівень 3: Особиста хмара та приватність (головні заміни підписок)

### 4. Vaultwarden — приватний менеджер паролів
Ультралегкий клон сервера Bitwarden на Rust, який споживає менше 50 МБ RAM, підтримує офіційні додатки Bitwarden на всіх ОС, Passkeys, 2FA та автоматичне заповнення. Це додаток №1, який варто підняти в перший же день.
* **Повний гайд:** [Vaultwarden у Docker із SSL та шифрованими бекапами](/posts/vaultwarden-bitwarden-docker-ssl-backups/).

### 5. Immich — повноцінна заміна Google Photos та iCloud
Головна причина, через яку тисячі людей заводять домашній сервер. Блискавичний мобільний додаток із фоновим бекапом фото й відео зі смартфонів усієї родини, локальне розпізнавання облич, пошук по об'єктах, карта подорожей і нуль щомісячної оплати за гігабайти хмари.
* **Повний гайд:** [Розгортання Immich у Homelab](/posts/immich-selfhosted-google-photos-homelab/).

### 6. Paperless-ngx — розумний архів чеків, гарантійок і PDF
Сфотографували чек біля каси або переслали PDF-квитанцію за комуналку на пошту — і Paperless-ngx сам розпізнає весь текст через **Tesseract OCR (`ukr+eng`)**, розставить теги й зробить документ пошуковим за 0.2 секунди.
* **Повний гайд:** [Paperless-ngx + OCR українською у Docker](/posts/paperless-ngx-docker-ocr-smart-archive-guide/).

---

## Рівень 4: Домашній кінотеатр та бібліотеки

### 7. Jellyfin + стек `*arr` (`Seerr` + `Prowlarr` + `Radarr` + `Sonarr`)
Відкрита альтернатива Plex і комерційним стримінгам без підписок та нав'язливої телеметрії. У парі з апаратним **Intel QuickSync (`UHD 630` / `N100`)** Jellyfin легко тягне 4K HDR транскодинг із навантаженням на CPU менше 10%, а зв'язка **Seerr + Prowlarr + Radarr + Sonarr** автоматизує запити й сортування бібліотеки з українською озвучкою.
* **Повні гайди:** [Прокидання Intel QuickSync у LXC](/posts/proxmox-lxc-vs-vm-docker-quicksync-guide/) та [автоматизація домашньої медіатеки стеком *arr + Seerr](/posts/arr-stack-seerr-prowlarr-radarr-sonarr-proxmox-truenas-guide/).

### 8. Homepage + щоденні міні-утиліти (`IT-Tools`, `Stirling-PDF`, `Karakeep`)
Щоб не тримати в голові 20 портів і закладок, об'єднайте все в красивий стартовий екран **Homepage** із живими віджетами Docker, Proxmox та черги завантажень. А поруч додайте кілька крихітних утиліт вихідного дня — **IT-Tools** (~15 МБ), **Stirling-PDF** та розумні закладки **Karakeep**.
* **Повні гайди:** [Дашборд Homepage](/posts/homepage-dashboard-truenas-docker-setup/) та [7 легких self-hosted Docker-сервісів вихідного дня](/posts/7-lightweight-self-hosted-docker-apps-weekend-guide/).

---

## Рівень 5: Моніторинг, сповіщення та локальний ШІ

### 9. Beszel + Uptime Kuma — тихий контроль 24/7
Якщо класичний стек Prometheus + Grafana здається занадто важким для старту — **Beszel** дає графіки CPU, RAM, температури, дисків і кожного Docker-контейнера за 2 хвилини й бере лічені мегабайти пам'яті. У парі з **Uptime Kuma** та алертами в Telegram/ntfy ви дізнаєтеся про падіння сервісу чи брак пам'яті (`Exit Code 137`) раніше за домашніх.
* **Повні гайди:** [Легкий моніторинг Beszel](/posts/beszel-lightweight-docker-monitoring-vps/), [алерти в Telegram та ntfy](/posts/server-alerts-telegram-ntfy-docker/) і [захист від OOM Killer через ZRAM](/posts/linux-oom-killer-exit-code-137-zram-vps-guide/).

### 10. Ollama + Open WebUI — власний приватний ШІ офлайн
Локальні моделі (`Llama`, `Qwen`, `Gemma`) у 2026–2027 стали достатньо розумними й компактними, щоб допомагати з тегуванням документів у Paperless-ngx, закладок у Karakeep, генерацією коду або приватними нотатками — без відправки жодного рядка ваших даних у сторонні хмари.
* **Повний гайд:** [Локальний ШІ з Ollama та Open WebUI у Docker](/posts/local-ai-ollama-open-webui-docker/).

---

## З чого почати прямо на цих святах? (План на 3 вечори)

Щоб не перегоріти від великого списку, розбийте запуск на три спокійні вечори:

| Етап | Що піднімаємо | Результат |
| :--- | :--- | :--- |
| **Вечір 1 — База** | `Proxmox VE 9` + `AdGuard Home (LXC)` + `Ubuntu VM (Dockge + NPM)` | Чистий гіпервізор, блокування реклами, локальні HTTPS-домени |
| **Вечір 2 — Безпека й дані** | `NetBird` + `Vaultwarden` + `Immich` + `Paperless-ngx` | Власний VPN, паролі, бекап сімейних фото та архів чеків |
| **Вечір 3 — Комфорт** | `Jellyfin (QuickSync)` + `*arr/Seerr` + `Homepage` + `Beszel` | Автоматизований кінотеатр, єдиний дашборд і повний моніторинг |

Уся ця інфраструктура споживає менше електроенергії, ніж одна стара лампочка розжарювання, економить сотні доларів на рік на хмарних підписках і дарує справжнє інженерне задоволення. З наступаючими святами та стабільного аптайму у 2027 році!
