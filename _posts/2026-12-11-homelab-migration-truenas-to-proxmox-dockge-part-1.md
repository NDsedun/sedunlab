---
title: "Велика міграція Homelab (Частина 1): переносимо 15+ сервісів із TrueNAS SCALE на HP EliteDesk 800 G4 із Proxmox VE 9, Dockge та WUD"
date: 2026-12-11 14:30:00 +0200
categories: [homelab, devops]
tags: [proxmox, truenas, docker, dockge, wud, homelab, migration, minipc, self-hosted, virtualization]
image:
  path: /assets/img/posts/homelab-migration-part1-cover.jpg
  alt: Реальна міграція Homelab — перенесення 15+ Docker-сервісів із TrueNAS SCALE на міні-ПК HP EliteDesk 800 G4 із Proxmox VE 9
alt_lang_url: /posts/homelab-migration-truenas-to-proxmox-dockge-part-1-en/
---

[🇬🇧 Read this article in English](/posts/homelab-migration-truenas-to-proxmox-dockge-part-1-en/)

---

Нещодавно в [статті про архітектурний аудит Homelab](/posts/homelab-separation-truenas-proxmox-minipc-guide/) ми тільки планували відокремити обчислення від старого TrueNAS і тестували Proxmox у Hyper-V. Час теорії закінчився — **міграція офіційно відбулася!**

На робочому столі оселився 1-літровий корпоративний міні-ПК **HP EliteDesk 800 G4** (`Intel Core i5-8500`, 6 ядер, UHD Graphics 630), на нього став свіжий **Proxmox VE 9**, і всі 15+ сервісів, медіабібліотек та Docker-стеків переїхали з TrueNAS у нову дворівневу архітектуру.

Досвіду, тонких налаштувань і реальних «граблів» набралося стільки, що ми розбили цей бойовий звіт на **дві частини**:
* **Частина 1 (ви тут):** реальна карта мережі й IP-планування, налаштування BIOS + Wake-on-LAN, розгортання Proxmox VE 9, перехід на **Dockge + WUD** замість хаосу compose-файлів та повний розподіл усіх 15+ сервісів.
* **[Частина 2 (продовження)](/posts/proxmox-truenas-nfs-blackout-recovery-troubleshooting-part-2/):** бойове вирішення гонки стартів Proxmox vs TrueNAS NFS після блекаутів (`systemd`-демони самовідновлення) і чесна шпаргалка **9 реальних проблем**, на які ми натрапили під час переїзду.

---

## 1. Фінальна топологія мережі та золоте правило DHCP

Перше, що варто зробити *ще до* створення першої віртуалки в Proxmox — навести лад у локальній мережі. Наше перше ж правило, вистраждане практикою: **обмежити пул DHCP на роутері!**

На роутері (`LAN → DHCP Server`) ми обмежили динамічну видачу адрес діапазоном **`192.168.50.2 – 192.168.50.199`**, а діапазон **`.200 – .254`** зарезервували суворо під статичні сервери, VM та LXC-контейнери. Чому це критично? Без цього смартфон чи розумна лампочка можуть випадково перехопити статичну адресу вашого DNS-сервера — і вся домашня мережа отримає `connection refused` на порту `53`!

![Карта мережі та архітектура Homelab: Proxmox VE 9 на HP EliteDesk 800 G4 + TrueNAS SCALE](/assets/img/posts/homelab-migration-network-topology-map.jpg)
_Мал. 1. Бойова топологія після міграції: роутер, міні-ПК Proxmox VE 9 із розподілом на LXC/VM та чисте ZFS-сховище TrueNAS SCALE_

### Таблиця вузлів і статичних IP-адрес

| Вузол / Сервіс | Тип | IP-адреса | Основний порт / UI | Призначення |
| :--- | :--- | :--- | :--- | :--- |
| **Роутер** | Шлюз | `192.168.50.1` | `:8443` (HTTPS) | Шлюз, DHCP (`.2–.199`), Primary DNS → `.221` |
| **TrueNAS SCALE** | Bare-metal | `192.168.50.67` | `:4434` (HTTPS), `:9100` | Чисте ZFS-сховище (`storage`), NFSv4, `transmission` + `node-exporter` |
| **`pve` (HP 800 G4)** | Proxmox VE 9 | `192.168.50.220` | `:8006` (HTTPS), `:9100` | Гіпервізор (`i5-8500`, 6 ядер, 8 GB RAM, SSD 256 GB) |
| **`adguard` (`CT 100`)** | Proxmox LXC | `192.168.50.221` | `:80` (UI), `:53` (DNS) | Локальний DNS (`*.home.example.com`) і блокування реклами |
| **`ubuntu-docker` (`VM 101`)** | Proxmox VM | `192.168.50.222` | `:5001` (Dockge) | Ubuntu 24.04 LTS (4 vCPU, 4 GB RAM, 80 GB) — усі Docker-стеки |
| **`jellyfin` (`CT 102`)** | Proxmox LXC | `192.168.50.223` | `:8096` | Медіасервер із апаратним Intel QuickSync (`UHD 630`) |
| **`plex` (`CT 103`)** | Proxmox LXC | `192.168.50.224` | `:32400/web` | Окремий LXC для тестів (легко видалити, коли не потрібен) |

---

## 2. Залізо, BIOS та Wake-on-LAN (щоб переживати блекаути без рук)

### HP EliteDesk 800 G4 (`192.168.50.220`)
Міні-ПК приїхав із 6-ядерним `Intel Core i5-8500`, `8 GB DDR4` (ще один слот SO-DIMM вільний під майбутній апгрейд до `16 GB`) та SSD на `256 GB` (плюс вільний другий слот M.2 під наявний Samsung 512 GB NVMe).

Ключові пункти в BIOS HP (`F10`), які ми виставили одразу:
* **`Advanced → Secure Boot Configuration`:** Secure Boot → **Disabled** (інакше Proxmox не завантажиться).
* **`Advanced → System Options`:** `VTx` → **Enabled**, `VT-d` → **Enabled** (апаратна віртуалізація KVM).
* **`Advanced → Boot Options`:** `After Power Loss` → **`Power On`** (автостарт міні-ПК щойно повернеться світло).
* **`Advanced → Power Management Options`:** `S5 Maximum Power Savings` → **Unchecked** (критично для роботи Wake-on-LAN!), а `Runtime` та `Extended Idle` енергозбереження → **Checked**.
* **`Advanced → Built-In Device Options`:** `Wake On LAN` → **`Boot to Hard Drive`**.

### TrueNAS SCALE (`192.168.50.67`) — як гарантовано завести Wake-on-LAN
На старій платі `ASUS P8B75-V` (i5-3550, 24 GB DDR3) у BIOS (`Advanced → APM`) обов'язково виставили:
* **`ErP Ready`** → **Disabled** *(увімкнений ErP повністю знеструмлює мережеву карту і вбиває WoL!)*
* **`Power On By PCI-E/PCI`** → **Enabled**.

І головний штрих усередині самого TrueNAS SCALE: інтерфейс `enp3s0` після перезавантаження іноді скидає прапорець Wake-on-LAN. Щоб закріпити його назавжди, додали скрипт у **`System → Advanced Settings → Init/Shutdown Scripts`**:
* **Type:** `Command` | **When:** `Post Init` | **Command:** `ethtool -s enp3s0 wol g`

Перевірка в консолі TrueNAS:
```bash
sudo ethtool enp3s0 | grep -i wake
# Має показати: Wake-on: g
```

---

## 3. Базове налаштування Proxmox VE 9

Після інсталяції Proxmox VE 9 зробили чотири базові кроки:

1. **Безкоштовні репозиторії:** у `pve → Updates → Repositories` вимкнули `pve-enterprise` та `ceph` enterprise і додали **`No-Subscription`**.
2. **Моніторинг самого заліза HP у Grafana:** поставили `prometheus-node-exporter` (порт `9100`) прямо на хост Proxmox:
   ```bash
   apt update && apt install -y prometheus-node-exporter
   systemctl enable --now prometheus-node-exporter
   ```
3. **Чистий розподіл сховищ (`Datacenter → Storage`):**
   * `local` (~64 GB) — ОС Proxmox, ISO та шаблони *(прибрали галочку `Backup`, щоб випадково не забити локальний SSD бекапами!)*.
   * `local-lvm` (~141 GB, LVM-Thin) — диски всіх VM і LXC.
   * `proxmox_backups` (NFS `192.168.50.67:/mnt/storage/proxmox-backups`) — автоматичні нічні бекапи (`Snapshot`, `ZSTD`, `Keep Last: 3`).
4. **Порядок запуску (`Options → Start/Shutdown order`):**
   * **`CT 100 (adguard)`:** `Start at boot: Yes`, `Order: 1`, `Startup delay: 5s` (DNS завжди стартує першим!).
   * **`VM 101 (ubuntu-docker)`:** `Start at boot: Yes`, `Order: 2`.
   * **`CT 102 (jellyfin)` / `CT 103 (plex)`:** `Start at boot: No` (`pct set 102 -onboot 0`) — чому саме так і як їх запускає розумний `systemd`-демон після підняття TrueNAS NFS, детально розберемо у [Частині 2](/posts/proxmox-truenas-nfs-blackout-recovery-troubleshooting-part-2/)!

---

## 4. Dockge + WUD: ідеальна зв'язка для 15+ Docker-контейнерів

Замість важкого Portainer (який ховає compose-файли в свою закриту базу) на віртуальній машині `ubuntu-docker` (`192.168.50.222`) ми розгорнули **Dockge** (від автора *Uptime Kuma*).

Усі стеки тепер живуть прозоро в звичайній файловій системі в **`/opt/stacks/`**, а Dockge (`:5001`) дає красивий вебінтерфейс, живі логи, редактор YAML і кнопку `Update` в один клік!

Ось повна карта всіх 11 стеків (15+ контейнерів), які переїхали на `ubuntu-docker`:

| Стек (`/opt/stacks/...`) | Контейнер(и) | Порт | Особливості міграції |
| :--- | :--- | :--- | :--- |
| **`gateway`** | `nginx-proxy-manager` | `80`, `81`, `443` | Reverse Proxy + SSL для `*.home.example.com` |
| **`monitoring`** | `grafana`, `prometheus`, `node-exporter`, `docker-proxy` | `3000`, `9090`, `2375` | Prometheus опитує `ubuntu-docker`, `pve` (`.220:9100`), `truenas` (`.67:9100`) і зовнішній VPS |
| **`couchdb`** | `couchdb` | `5984` | Синхронізація бази знань Obsidian (`notes.home.example.com`) |
| **`tuya-dashboard`** | `tuya-dashboard` | `3080` (`host`) | Панель розумного дому (збірка з вихідників `--build`) |
| **`homepage`** | `homepage` | `30054` | Єдиний дашборд Homelab із читанням `/var/run/docker.sock:ro` |
| **`uptime-kuma`** | `uptime-kuma` (`v2`) | `3001` | Мігрували одразу на v2 + статус-сторінка `homelab` для Homepage |
| **`audiobookshelf`** | `audiobookshelf` | `30067` | База й кеш на швидкому SSD, аудіокниги по NFS `/mnt/truenas/media/Abooks` |
| **`kavita`** | `kavita` | `30069` | Електронна бібліотека по NFS `/mnt/truenas/media/Books` |
| **`photoprism`** | `photoprism` | `2342` | Оригінали винесли з надр `.ix-apps` у чистий датасет `/mnt/storage/Media/Photos` |
| **`navidrome`** | `navidrome` | `4533` | Легкий музичний сервер OpenSubsonic (у парі з клієнтом **Symfonium** на Android!) |
| **`wud`** | `wud` (`getwud/wud:latest`) | `3005` | **What's Up Docker** — щодня о 09:00 перевіряє оновлення всіх образів! |

### Як виглядає щоденне оновлення тепер?
1. Відкриваємо **WUD (`:3005`)** — одразу бачимо, для яких контейнерів вийшли свіжі версії (а в майбутньому можна просто розкоментувати `WUD_TRIGGER_TELEGRAM_*` для автопушів у Telegram).
2. Відкриваємо **Dockge (`:5001`)**:
   * Для мінорних `:latest` — просто тиснемо **`Update`**.
   * Для мажорних апгрейдів (як перехід `uptime-kuma:1 → :2`) — спершу за 2 секунди робимо **Snapshot** на `VM 101` у Proxmox, і лише потім міняємо тег у Dockge!
3. LXC-контейнери (`AdGuard`, `Jellyfin`, `Plex`), розгорнуті через *Proxmox VE Helper-Scripts*, оновлюються взагалі однією командою `update` у консолі контейнера.

---

## 5. Медіасервери LXC та локальний DNS

* **AdGuard Home (`CT 100`, `.221`):** перенесли старий `AdGuardHome.yaml` у `/opt/AdGuardHome/`, а в **`Фільтри → Перезапис DNS`** прописали wildcard `*.home.example.com → 192.168.50.222` (Nginx Proxy Manager).
* **Jellyfin (`CT 102`, `.223`) і Plex (`CT 103`, `.224`):** обидва LXC отримали спільний доступ до апаратного транскодингу **Intel QuickSync (`UHD 630`, `/dev/dri/renderD128`)** та bind-монти медіатеки з хоста Proxmox:
  ```bash
  pct set 102 -mp0 /mnt/truenas-media/Video,mp=/mnt/Video
  pct set 102 -mp1 /mnt/truenas-media/Music,mp=/mnt/Audio
  ```
  *(Bind-mount теки з фільмами та музикою автоматично ігноруються під час бекапів Proxmox, тож нічний бекап Jellyfin важить лічені мегабайти!)*

---

## Що далі?

У першій частині ми зібрали фундамент: чиста карта IP, налаштовані BIOS і WoL, Proxmox VE 9, Dockge + WUD і 15+ перенесених контейнерів.

Але справжня перевірка боєм почалася, коли ми **зімітували відключення світла** і зіткнулися з підступною гонкою стартів між швидким HP Mini-PC (25 секунд) та повільним TrueNAS NFS (3 хвилини), а також із десятком дрібних, але дуже «болючих» багів міграції (`.ppstorage` у PhotoPrism, WUD 9, дочірні датасети ZFS, віджети Homepage).

👉 **Читайте продовження прямо зараз:** [Частина 2: Гонка стартів після блекауту, systemd-скрипти автолікування NFS та 9 реальних граблів міграції Proxmox + TrueNAS](/posts/proxmox-truenas-nfs-blackout-recovery-troubleshooting-part-2/)!
