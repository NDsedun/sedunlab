---
title: "Автоматизація домашньої медіатеки: піднімаємо стек *arr (Seerr + Prowlarr + Radarr + Sonarr) у Docker на Proxmox + TrueNAS + Jellyfin"
date: 2026-12-18 19:00:00 +0200
categories: [homelab, docker]
tags: [arr-stack, seerr, prowlarr, radarr, sonarr, jellyfin, proxmox, truenas, docker, homelab]
image:
  path: /assets/img/posts/arr-stack-seerr-proxmox-jellyfin-cover.jpg
  alt: Автоматизація домашнього кінотеатру — стек Seerr, Prowlarr, Radarr, Sonarr на Proxmox VE 9, TrueNAS та Jellyfin
alt_lang_url: /posts/arr-stack-seerr-prowlarr-radarr-sonarr-proxmox-truenas-guide-en/
---

[🇬🇧 Read this article in English](/posts/arr-stack-seerr-prowlarr-radarr-sonarr-proxmox-truenas-guide-en/)

---

Після [великої міграції нашого Homelab](/posts/homelab-migration-truenas-to-proxmox-dockge-part-1/) на міні-ПК **HP EliteDesk 800 G4** (`Proxmox VE 9`) із чистим ZFS-сховищем **TrueNAS SCALE** та **Jellyfin** на Intel QuickSync залишався останній штрих — прибрати ручну рутину із завантаженням, сортуванням і перейменуванням файлів.

Ідея проста: перетворити домашній **Jellyfin** на зручний автоматизований кінотеатр. Відкриваєш із браузера чи смартфона (вдома або через VPN) красиву вітрину **`Seerr`**, тиснемо одну кнопку **`Request`** на фільмі чи серіалі — і далі конвеєр сам шукає потрібний реліз із правильними аудіодоріжками, ставить у чергу на TrueNAS, за частку секунди перекладає у відповідну папку й оновлює бібліотеку в `Jellyfin`!

Сьогодні розберемо повну бойову конфігурацію стеку **`Seerr` + `Prowlarr` + `Radarr` + `Sonarr`** у **Dockge**, головний секрет миттєвих атомарних переміщень по NFS, налаштування `Custom Formats` для української озвучки та **6 реальних підводних каменів**, на які ми натрапили під час запуску!

---

## 1. Архітектура конвеєра: хто за що відповідає

Наша бойова схема спирається на вже знайому топологію:
* **`ubuntu-docker` (`VM 101`, `192.168.50.222`)** — тут у Dockge крутяться всі 4 сервіси `*arr`.
* **`TrueNAS SCALE` (`192.168.50.67`)** — зберігає ZFS-пул `/mnt/storage/Media` і тримає локальний **Transmission**, щоб важкий мережевий трафік завантаження писався прямо на диски без зайвого прогону через локальну мережу.
* **`Jellyfin` (`CT 102`, `192.168.50.223`)** — LXC-контейнер із апаратним транскодингом Intel QuickSync (`UHD 630`).

![Схема конвеєра автоматизації домашньої медіатеки *arr + Seerr + Jellyfin](/assets/img/posts/arr-stack-automation-pipeline-diagram.jpg)
_Мал. 1. Повний конвеєр автоматизації: від натискання Request у Seerr до появи фільму в Jellyfin зі статусом Available_

Ролі компонентів:
* **`Seerr` (`:5055`)** — *новий об'єднаний проєкт, який офіційно злив воєдино колишні `Jellyseerr` та `Overseerr`!* Красива вітрина-каталог із трендами, пошуком та двосторонньою синхронізацією з `Jellyfin` (одразу показує зелену плашку `Available` на фільмах, які вже є в бібліотеці).
* **`Prowlarr` (`:9696`)** — єдиний менеджер індексаторів. Налаштовуєте джерела один раз у `Prowlarr`, і він автоматично синхронізує їх у `Radarr` та `Sonarr` (`Full Sync`).
* **`Radarr` (`:7878`)** — автоматизація бібліотеки **фільмів** (контроль якості, мови, перейменування та імпорт).
* **`Sonarr` (`:8989`)** — те саме для **серіалів** (відстеження нових епізодів і сезонів).

---

## 2. Критичний принцип для TrueNAS + NFS: єдина точка монтування (`/data`)

Найпоширеніша помилка 90% новачків — монтувати в `Radarr` та `Sonarr` дві окремі папки: `/downloads` і `/movies`. Коли це два різні томи (або два різні ZFS-датасети), Linux вважає їх різними файловими системами — і після завершення завантаження Docker-віртуалка змушена **викачувати 40 ГБ 4K-фільм із TrueNAS по мережі й одразу записувати його назад на TrueNAS!**

Рішення — тримати папку завантажень і бібліотеку в **одному ZFS-датасеті** (`/mnt/storage/Media`) і монтувати його в контейнери **одним спільним коренем `/data`**:

```text
/mnt/storage/Media/           (TrueNAS)  →  /mnt/truenas/media (ubuntu-docker)  →  /data (Radarr/Sonarr)
├── TMP/                      ← сюди качає Transmission (/data/TMP)
└── Video/
    ├── Movies/               ← сюди Radarr перекладає фільми (/data/Video/Movies)
    ├── Series/               ← сюди Sonarr перекладає серіали (/data/Video/Series)
    └── Mults/                ← мультики
```

![Порівняння двох окремих точок монтування проти єдиного кореня /data на TrueNAS NFS](/assets/img/posts/truenas-nfs-atomic-move-hardlinks.jpg)
_Мал. 2. Чому єдина точка монтування `/data` критична: атомарне переміщення (або hardlink) відбувається за частку секунди всередині ZFS без подвійного навантаження на мережу_

---

## 3. Розгортання в Dockge: єдиний `compose.yaml`

Увесь стек (`Prowlarr` + `Radarr` + `Sonarr` + `Seerr`) у роботі споживає близько **500–750 MiB RAM** *(тому для міні-ПК HP EliteDesk 800 G4 разом з іншими 15 контейнерами дуже бажано мати 16 GB RAM на хості)*.

### Підготовка прав для `Seerr` (важливо!)
Контейнер `Seerr` працює від вбудованого користувача `node` із `UID 1000`. Щоб він не впав із `Permission Denied` при першому старті, заздалегідь створіть його теку з правильним власником:

```bash
sudo mkdir -p /opt/stacks/arr/seerr/config
sudo chown -R 1000:1000 /opt/stacks/arr/seerr/config
```

### Стек `arr` у Dockge (`/opt/stacks/arr/compose.yaml`)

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
> **Не забудьте про захист від блекаутів!** Оскільки `radarr` і `sonarr` залежать від NFS-шари `/mnt/truenas/media`, просто допишіть `radarr sonarr` у наш демон самовідновлення `/usr/local/bin/restart-nfs-docker.sh` із [Частини 2 гайду по міграції](/posts/proxmox-truenas-nfs-blackout-recovery-troubleshooting-part-2/). Тоді після повернення TrueNAS вони самі перезапустяться вже з живою шарою!

---

## 4. Покрокове зв'язування всіх 4 сервісів

### Крок 1. `Radarr` (`:7878`) та `Sonarr` (`:8989`)
1. **Папка бібліотеки (`Settings → Media Management → Add Root Folder`):**
   * У `Radarr`: **`/data/Video/Movies`**
   * У `Sonarr`: **`/data/Video/Series`**
2. **Підключення Transmission (`Settings → Download Clients → + → Transmission`):**
   * **Host:** `192.168.50.67` *(TrueNAS)* | **Port:** `30096` (або `9091`) | **URL Base:** `/transmission/`.
   * **Remote Path Mappings** (унизу тієї ж сторінки — обов'язково, якщо всередині контейнера Transmission на TrueNAS папка завантажень має інший шлях, наприклад `/downloads` замість `/data/TMP`):
     * `Host`: `192.168.50.67` | `Remote Path`: `/downloads/` | `Local Path`: `/data/TMP/`.
3. Скопіюйте **`API Key`** у `Settings → General → Security` з обох додатків.

### Крок 2. `Prowlarr` (`:9696`) — синхронізація по внутрішній мережі Docker
У **`Settings → Apps → +`** додайте `Radarr` та `Sonarr`.  
**Важливий нюанс:** оскільки всі 4 контейнери живуть в одній Docker-мережі, вказуйте їхні **внутрішні імена сервісів** (а не зовнішній домен за reverse proxy!):
* **Prowlarr Server:** `http://prowlarr:9696`
* **Radarr Server:** `http://radarr:7878` + `API Key` (`Sync Level: Full Sync`)
* **Sonarr Server:** `http://sonarr:8989` + `API Key` (`Sync Level: Full Sync`)

Індексатори додаються у головному меню ліворуч (**`Indexers → + Add Indexer`**), де зручно розставити пріоритети (`Indexer Priority: 1` для локальних україномовних індексаторів, `Indexer Priority: 50` для міжнародних). Після збереження `Prowlarr` автоматично синхронізує їх у `Radarr` та `Sonarr`.

### Крок 3. Розумний фільтр української озвучки (`Custom Formats`) 🇺🇦
У сучасних `Radarr` та `Sonarr v4` найчистіший спосіб відбирати український дубляж — **`Custom Formats`** (налаштовується однаково в обох додатках):

1. **`Settings → Custom Formats → +`:**
   * **Name:** `Ukrainian`
   * **`+ Add Condition` → `Release Title`:**
     * **Name:** `UKR`
     * **Regular Expression:** `\b(ukr|ukrainian|укр|ua)\b`
2. **`Settings → Profiles` → відкрийте ваш профіль якості (наприклад, `HD-1080p`):**
   * Навпроти `Ukrainian` виставте бал **`1000`**.
   * **`Minimum Custom Format Score`:**
     * **`1000`** — качати суворо **лише** релізи з українською доріжкою.
     * **`0`** — давати максимальний **пріоритет** українській, але дозволити оригінал, якщо дубляжу ще немає.
   * У `Radarr` залиште поле `Language` у значенні **`Any`**, щоб воно не конфліктувало з нашим Custom Format.

> [!IMPORTANT]
> **Практична хитрість:** Не додавайте виключення (від'ємні бали) для інших мов у назві релізу! Багато якісних мультимовних BDRip/WEB-DL релізів мають кілька аудіодоріжок одночасно (наприклад, `Ukr.Eng` або тримовні доріжки), і таке виключення просто заблокує ідеальний реліз з українським дубляжем.

### Крок 4. `Seerr` (`:5055`) — вітрина й синхронізація з `Jellyfin`
1. Відкрийте `http://192.168.50.222:5055` → **`Sign in with Jellyfin`**:
   * **Jellyfin URL:** `http://192.168.50.223` | **Port:** `8096`
   * **Email Address:** обов'язково вкажіть валідний email (наприклад, `admin@example.com`), інакше кнопка входу залишиться неактивною!
   * Введіть логін/пароль адміна Jellyfin → **`Sign In`**.
2. На етапі **Configure Media Server** активуйте потрібні бібліотеки (`Фільми`, `Серіали`, `Мультики`) і натисніть **`Sync Libraries`**.
3. На етапі **Configure Services** додайте `Radarr` (`Host: radarr`, `Port: 7878`, `/data/Video/Movies`, **`Default Server`** ✅) та `Sonarr` (`Host: sonarr`, `Port: 8989`, `/data/Video/Series`, **`Default Server`** ✅).

Для зручного доступу з телефону поза домом виведіть `Seerr` через [Nginx Proxy Manager](/posts/local-domains-adguard-nginx-proxy/) на локальний домен **`requests.home.example.com`** (доступний виключно по WireGuard / [NetBird](/posts/netbird-vs-tailscale-headscale-self-hosted-vpn-guide/) без жодного відкритого порту на роутері!), додайте живі віджети в **Homepage**, а **WUD** автоматично стежитиме за оновленнями всіх 4 контейнерів.

---

## 5. Шпаргалка: 6 реальних підводних каменів (Симптом → Фікс)

| Ситуація | У чому підступ | Як вирішити |
| :--- | :--- | :--- |
| Не можете знайти офіційний **`Jellyseerr`** | Проєкти `Jellyseerr` та `Overseerr` офіційно об'єдналися | Використовуйте єдиний образ **`ghcr.io/seerr-team/seerr:latest`** |
| Кнопка **`Sign In`** у `Seerr` сіра й не натискається | Порожнє поле **`Email Address`** | Вкажіть будь-який валідний email (напр. `admin@example.com`) навіть для локального входу Jellyfin |
| `Unable to connect to proxy` при додаванні індексатора в `Prowlarr` | Ви випадково зайшли в `Settings → Indexers → Indexer Proxies` | Індексатори додаються в головному меню ліворуч: **`Indexers → + Add Indexer`** |
| `Prowlarr URL is invalid` при зв'язуванні з `Radarr`/`Sonarr` | Вказано зовнішній домен за реверс-проксі або HTTPS | Використовуйте внутрішні Docker-імена: `http://prowlarr:9696`, `http://radarr:7878`, `http://sonarr:8989` |
| Фільм додано в `Radarr`, але нічого не качається | Реліз не проходить по профілю якості або `Minimum Custom Format Score` | Відкрийте фільм → **`Search → Interactive Search`** і наведіть курсор на червоний знак `!` — побачите точну причину |
| Відсіюються мультимовні релізи з українською доріжкою | Додано виключення (від'ємні бали) для інших мов у Custom Formats | Не додавайте виключення на сусідні мови — давайте **`+1000`** за `\b(ukr|ukrainian|укр|ua)\b` і ставте `Minimum Score: 1000` |

---

## Підсумки

Увесь стек **`Seerr + Prowlarr + Radarr + Sonarr`** ставиться в Dockge за 10 хвилин, споживає до 750 МБ RAM, не ганяє гігабайти відео по локалці завдяки єдиному NFS-кореню `/data` і повністю інтегрується в домашній `Jellyfin` із QuickSync. Тепер поповнити сімейну відеотеку з українською озвучкою справді можна в один тап зі смартфона!
