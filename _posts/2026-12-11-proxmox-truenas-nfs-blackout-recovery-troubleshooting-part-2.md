---
title: "Велика міграція Homelab (Частина 2): перемагаємо гонку стартів Proxmox + TrueNAS NFS після блекауту та 9 реальних граблів переїзду"
date: 2026-12-11 15:00:00 +0200
categories: [homelab, devops]
tags: [proxmox, truenas, nfs, systemd, docker, zfs, homelab, troubleshooting, blackout, linux]
image:
  path: /assets/img/posts/homelab-nfs-recovery-part2-cover.jpg
  alt: Автоматичне відновлення медіасервісів Proxmox та Docker після блекауту та підняття TrueNAS NFS
alt_lang_url: /posts/proxmox-truenas-nfs-blackout-recovery-troubleshooting-part-2-en/
---

[🇬🇧 Read this article in English](/posts/proxmox-truenas-nfs-blackout-recovery-troubleshooting-part-2-en/)

---

У [першій частині звіту про міграцію](/posts/homelab-migration-truenas-to-proxmox-dockge-part-1/) ми перенесли 15+ сервісів із TrueNAS SCALE на міні-ПК **HP EliteDesk 800 G4** із **Proxmox VE 9** та **Dockge**. Здавалося, можна відкривати шампанське — але справжній іспит будь-якого розділеного Homelab починається після першого ж **перезавантаження або блекауту**!

Виявилося, що коли сервіси й файлове сховище живуть на різних залізках, ви миттєво знайомитеся з класичною розподіленою проблемою — **гонкою стартів (Boot Race Condition)**:
* Міні-ПК **HP EliteDesk (Proxmox VE 9)** на SSD завантажується за **20–30 секунд**.
* Старий **TrueNAS SCALE** із ZFS-масивом піднімає диски й NFS-сервер за **2–3 хвилини** (або взагалі вмикається вручну пізніше!).

У результаті через 30 секунд після появи світла **Jellyfin / Plex** у LXC та **Audiobookshelf / Kavita / PhotoPrism / Navidrome** у Docker стартують, бачать *порожні* папки замість NFS-шар — і падають із `502 Bad Gateway` або завислими бібліотеками.

Сьогодні покажу, як ми раз і назавжди вирішили це через **безпечний `/etc/fstab` та два фонових `systemd`-демони самовідновлення**, розберемо критичну пастку дочірніх ZFS-датасетів у NFS, і поділюся чесною шпаргалкою **9 реальних проблем**, на які ми натрапили під час міграції!

---

## 1. Правильний NFSv4 на TrueNAS SCALE і пастка дочірніх ZFS-датасетів

Щоб Proxmox і `ubuntu-docker` коректно бачили всі файли без помилок `Permission Denied`, на TrueNAS (`192.168.50.67`) налаштували три NFS-шари:

| Датасет (Path) | Мережа | Права (Advanced Options) | Хто використовує |
| :--- | :--- | :--- | :--- |
| `/mnt/storage/proxmox-backups` | `192.168.50.0/24` | `Maproot User: root`, `Maproot Group: wheel` | Proxmox (`proxmox_backups`) |
| `/mnt/storage/Media` | `192.168.50.0/24` | `Mapall User: root`, `Mapall Group: wheel` | `ubuntu-docker` + `pve` (`Jellyfin`, `Plex`) |
| `/mnt/storage/Media/Photos` | `192.168.50.0/24` | `Mapall User: root`, `Mapall Group: wheel` | `ubuntu-docker` (`PhotoPrism`) |

> [!IMPORTANT]
> **Головна пастка ZFS + NFS:** Якщо всередині датасету `/mnt/storage/Media` є окремий **дочірній ZFS-датасет** (у нас це `/mnt/storage/Media/Photos`), то при монтуванні батьківської шари `/mnt/storage/Media` папка `Photos` буде **порожньою!** Протокол NFS за замовчуванням не перетинає межі файлових систем / дочірніх ZFS-датасетів. Його обов'язково потрібно розшарювати й монтувати окремим рядком!

### Безпечний `/etc/fstab` (щоб сервери не висли без TrueNAS)
Ніколи не пишіть звичайне `nfs defaults 0 0` — інакше при вимкненому NAS ваша Ubuntu VM зависне на завантаженні на 90 секунд або взагалі впаде в Emergency Mode.

На хості Proxmox (`pve`) у `/etc/fstab`:
```text
192.168.50.67:/mnt/storage/Media /mnt/truenas-media nfs defaults,_netdev,nofail,x-systemd.automount 0 0
```

Усередині `ubuntu-docker` (`VM 101`) у `/etc/fstab`:
```text
192.168.50.67:/mnt/storage/Media /mnt/truenas/media nfs defaults,_netdev,nofail,x-systemd.automount 0 0
192.168.50.67:/mnt/storage/Media/Photos /mnt/truenas/photos nfs defaults,_netdev,nofail,x-systemd.automount 0 0
```

Комбінація **`_netdev,nofail,x-systemd.automount`** творить дива: система завантажується миттєво навіть без TrueNAS, а щойно TrueNAS з'являється в мережі, перше звернення до папки автоматично монтує NFS-шару на льоту!

---

## 2. Перемагаємо гонку стартів: два `systemd`-демони самовідновлення

Навіть з `automount` залишається нюанс: Docker-контейнери й LXC, які вже стартували *до* підняття NFS, тримають старий неактивний mount namespace (або встигли впасти на старті).

Ми вирішили цю задачу архітектурно чисто — два крихітні фонових `systemd`-сервіси (~0% CPU), які чергують 24/7 і відстежують перехід порту NFS (`192.168.50.67:2049`) зі стану **`DOWN → UP`**:

![Схема вирішення гонки стартів Proxmox та TrueNAS NFS після блекауту](/assets/img/posts/proxmox-truenas-nfs-race-condition-fix.jpg)
_Мал. 1. Порівняння поведінки після блекауту: гонка стартів із помилкою 502 проти автоматичного самовідновлення через systemd-демони_

### Демон №1 — на хості Proxmox (`start-media-ct.service`)
Спочатку вимикаємо стандартний автозапуск медіа-LXC у Proxmox, щоб вони не стартували вхолосту:
```bash
pct set 102 -onboot 0   # Jellyfin
pct set 103 -onboot 0   # Plex (якщо встановлений)
```

Створюємо скрипт `/usr/local/bin/start-media-ct.sh`:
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
*(Якщо згодом ви видалите `CT 103`, умова `if pct status "$ctid"` тихо пропустить його без жодної помилки!)*

Оформлюємо як `systemd`-сервіс `/etc/systemd/system/start-media-ct.service`:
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

Активуємо:
```bash
chmod +x /usr/local/bin/start-media-ct.sh
systemctl daemon-reload
systemctl enable --now start-media-ct.service
```

### Демон №2 — усередині `ubuntu-docker` (`restart-nfs-docker.service`)
За тим самим принципом створюємо `/usr/local/bin/restart-nfs-docker.sh` на Docker-віртуалці:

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

Підключаємо через `/etc/systemd/system/restart-nfs-docker.service` (аналогічно з `After=docker.service network-online.target`), запускаємо `sudo systemctl enable --now restart-nfs-docker.service` — і тепер **будь-який ребут TrueNAS чи повернення світла після блекауту відновлює 100% медіасервісів без вашої участі!**

---

## 3. Шпаргалка бою: 9 реальних граблів міграції (Симптом → Фікс)

Кожна міграція в реальному житті підкидає сюрпризи, про які мовчать рекламні туторіали. Зібрав усі 9 проблем, на які ми реально натрапили, щоб ви не витрачали на них години дебагу:

| № | Симптом | Справжня причина | Швидкий фікс |
| :--- | :--- | :--- | :--- |
| **1** | Локальні домени не відкриваються, `192.168.50.221:53 connection refused` | Конфлікт статичного IP AdGuard із Wi-Fi пристроєм через занадто широкий DHCP-пул роутера | Обмежити DHCP-пул на роутері до `.199`, перепідключити конфліктний гаджет |
| **2** | У Firefox Developer Edition не працюють локальні `*.home.example.com` | Браузер ігнорує локальний AdGuard через увімкнений **DNS over HTTPS (DoH)** | Вимкнути DoH у налаштуваннях Firefox або додати `home.example.com` у винятки |
| **3** | `PhotoPrism` падає на старті (`found a .ppstorage file in the originals path`) | Після перенесення фото з TrueNAS у папці оригіналів залишився прихований маркер `.ppstorage` | `rm -f /mnt/truenas/photos/.ppstorage && docker restart photoprism` |
| **4** | `WUD` (What's Up Docker) не стартує (`Authentication is mandatory`) | У версії **WUD 9+** автентифікація стала обов'язковою за замовчуванням | Додати `WUD_AUTH_ADMIN_USER` та `WUD_AUTH_ADMIN_PASSWORD` у `compose.yaml` |
| **5** | Віджет `Uptime Kuma` у Homepage видає `Status Page Not Found` | У свіжій Uptime Kuma v2 не створено публічну сторінку статусу з потрібним slug | Створити в Uptime Kuma `Status Pages → New` зі slug `homelab` |
| **6** | Віджет `Nginx Proxy Manager` у Homepage пише `Protocol "https:" not supported` | Вказано домен `http://npm.home...`, який робить 301-редірект на `https://` | Вказати у віджеті пряму внутрішню адресу `http://192.168.50.222:81` |
| **7** | У Proxmox `VM → Backup` порожній список після щойно зробленого бекапу | У правому верхньому кутку фільтр сховища за замовчуванням стоїть на `local` | Перемкнути випадаючий список `Storage` на `proxmox_backups` |
| **8** | У Jellyfin зникли «Мультики» або змішалися «Серіали» з «Фільмами» | Обмеження доступу користувача або перекриття батьківської та дочірньої папок | Розділити бібліотеки суворо по окремих теках (`/mnt/Video/{Movies,Series,Mults}`) і перевірити права юзера |
| **9** | На свіжій Ubuntu 24.04 VM диск удвічі менший за виділені 80 GB | Інсталятор Ubuntu Server за замовчуванням віддає під корінь `/` лише 50% LVM | `sudo lvextend -l +100%FREE -r /dev/ubuntu-vg/ubuntu-lv` |

---

## 4. Що плануємо покращити далі (Roadmap апгрейдів)

Після тижня стабільної роботи нової схеми залишаються лише приємні апгрейди:
1. **Генеральне прибирання TrueNAS:** видалити стару зупинену Ubuntu VM та старі TrueNAS Apps — на ZFS-пулі миттєво звільниться **100+ GB** простору!
2. **Апгрейд RAM HP EliteDesk до 16 GB:** зараз `ubuntu-docker` використовує ~2.6 із 3.8 GiB, і друга планка `8 GB DDR4-2666 SO-DIMM` дозволить щедро видати Docker VM цілих 8 GB (+ вставити наявний **Samsung 512 GB NVMe** у вільний слот M.2!).
3. **Pull-бекапи зовнішнього VPS:** перейти від старого push по відкритому SSH-порту на **Pull-бекап із дому → TrueNAS** або **Restic + `rest-server` (`--append-only`)** через reverse proxy — щоб навіть у разі компрометації VPS зловмисник фізично не міг видалити старі бекапи.
4. **Локальний монітор на HP:** вивести на підключений екран легкий `btop` на `tty1` або кіоск-дашборд `Cage + Chromium` (Homepage / Grafana `?kiosk`) — причому це жодним чином не заважатиме апаратному QuickSync у Jellyfin!

---

## Підсумки дилогії

Переїзд із монолітного TrueNAS на зв'язку **Proxmox VE 9 (HP 800 G4) + TrueNAS SCALE (ZFS Storage)** — це один із найкращих апгрейдів, який можна зробити в домашній лабораторії. А додавши **Dockge + WUD** для прозорих оновлень та два легкі **`systemd`-демони самовідновлення NFS**, ви отримуєте систему, яка спокійно переживає блекаути, перезавантаження NAS і щоденні апдейти практично без вашого втручання!

*(Пропустили початок? Повертайтеся до [Частини 1: Архітектура, BIOS/WoL, Proxmox VE 9 та 15+ контейнерів у Dockge](/posts/homelab-migration-truenas-to-proxmox-dockge-part-1/)!)*
