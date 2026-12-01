---
title: "Proxmox VE у деталях: LXC проти VM — де тримати Docker, як підняти AdGuard на 60 МБ RAM і прокинути Intel QuickSync"
date: 2026-12-01 10:00:00 +0200
categories: [homelab, devops]
tags: [proxmox, lxc, vm, docker, quicksync, adguard, jellyfin, homelab, virtualization, linux]
image:
  path: /assets/img/posts/proxmox-lxc-vs-vm-docker-quicksync-cover.jpg
  alt: Proxmox VE — порівняння контейнерів LXC та віртуальних машин KVM для Docker, AdGuard Home та Intel QuickSync
alt_lang_url: /posts/proxmox-lxc-vs-vm-docker-quicksync-guide-en/
---

[🇬🇧 Read this article in English](/posts/proxmox-lxc-vs-vm-docker-quicksync-guide-en/)

---

У [попередній статті про еволюцію Homelab](/posts/homelab-separation-truenas-proxmox-minipc-guide/) ми розібрали, чому варто винести всі обчислення зі старого TrueNAS на окремий 1-літровий міні-ПК із **Proxmox VE**. Але щойно ви відкриваєте чистий вебінтерфейс Proxmox після інсталяції, перед вами одразу постає головна архітектурна дилема кожного новачка:

> **«Створювати повноцінну віртуальну машину (VM) чи LXC-контейнер? І куди, зрештою, краще ставити Docker — в LXC чи у VM?»**

Якщо піти неправильним шляхом на старті, можна або даремно спалити половину оперативної пам'яті міні-ПК, або зловити неприємні баги після першого ж оновлення ядра Linux.

Сьогодні розкладемо все по поличках: порівняємо архітектуру **LXC vs KVM VM** у цифрах, закриємо вічну суперечку про Docker, за 3 хвилини піднімемо безвідмовний **AdGuard Home на ~60 МБ RAM**, і налаштуємо сучасне прокидання **Intel QuickSync (`/dev/dri`)** для плавного апаратного 4K-транскодингу без зайвого болю.

![Архітектура Proxmox VE: порівняння LXC-контейнерів та KVM віртуальних машин](/assets/img/posts/proxmox-lxc-vs-vm-architecture-infographic.jpg)
_Мал. 1. Порівняння стеків Proxmox VE: ультралегкі LXC-контейнери зі спільним ядром проти повної ізоляції KVM VM_

---

## 1. LXC проти KVM VM: у чому фундаментальна різниця

У Proxmox VE живуть два зовсім різні світи віртуалізації, і кожен із них створений для своїх задач:

* **LXC (Linux Containers)** — це віртуалізація на рівні операційної системи. Контейнер **не має власного ядра Linux** — він ділить ядро хоста Proxmox, використовуючи механізми ізоляції `namespaces` та `cgroups`. По суті, це суперлегке, ізольоване Linux-оточення з мінімальним накладним навантаженням.
* **KVM VM (Virtual Machine)** — це повноцінна апаратна віртуалізація. Кожна VM отримує власний віртуальний BIOS/UEFI, власні віртуальні пристрої та **повністю незалежне ядро ОС** (хоч Ubuntu, хоч Debian, хоч Windows чи pfSense).

Ось як вони виглядають у реальному порівнянні на одному залізі (наприклад, на нашому тестовому `Ubuntu 24.04` / `Debian 12`):

| Параметр | LXC Container (Unprivileged) | KVM Virtual Machine |
| :--- | :--- | :--- |
| **Ядро ОС** | Спільне з хостом Proxmox (тільки Linux) | Повністю власне (Linux, Windows, BSD) |
| **Споживання RAM у простої** | **40–80 МБ** | **350–450 МБ** (мінімальний Ubuntu Server) |
| **Час завантаження** | **1–3 секунди** | **15–25 секунд** |
| **Ізоляція та безпека** | Висока (з `Unprivileged`), але ядро спільне | Максимальна (апаратна ізоляція KVM) |
| **Доступ до iGPU (QuickSync)** | **Спільний** для кількох контейнерів одночасно | Зазвичай **монопольний** (VFIO PCIe passthrough) |
| **Монтування NFS / SMB** | Потребує bind-монту через хост Proxmox | Нативно через `/etc/fstab` без обмежень |
| **Динамічний ресайз RAM/CPU** | Миттєво, на льоту | Потребує конфігурації hotplug або ребуту |
| **Live Migration між нодами** | З короткою паузою (restart) | Справжня безшовна міграція без даунтайму |

Різниця у споживанні ресурсів вражає: там, де на 8 або 16 ГБ оперативної пам'яті вміститься 3–4 важких VM, ви легко можете тримати **десяток LXC-контейнерів**, і система навіть не помітить навантаження.

---

## 2. Вічна суперечка: Docker в LXC чи Docker у VM?

На Reddit, форумах Proxmox та YouTube це найгарячіша тема останніх п'яти років. Частина ентузіастів запускає Docker прямо всередині LXC-контейнерів, щоб зекономити ~400 МБ оперативної пам'яті. Інші категорично радять ставити Docker виключно всередині VM.

**Що каже офіційна документація Proxmox VE?**  
Команда розробників Proxmox прямо рекомендує:
> *«If you want to run application containers, for example, Docker images, it is recommended that you run them inside a Proxmox QEMU VM. This will give you all the advantages of application containerization, while also providing the benefits that VMs offer, such as strong isolation from the host and the ability to live-migrate.»*

Чому «Docker всередині LXC» часто обертається головним болем у довгостроковій перспективі? Ось **4 реальні граблі**, на які регулярно наступають власники Homelab:

1. **Крихкість при оновленні ядра Proxmox:** Оскільки LXC сидить на ядрі хоста, мажорне оновлення Proxmox (наприклад, перехід на нову гілку ядра чи зміни в `AppArmor` / `cgroup v2`) може раптово зламати драйвер `overlay2` або мережеві правила `iptables`/`nftables` всередині Docker-контейнерів. У VM ваше ядро Ubuntu живе своїм стабільним життям.
2. **Подвійна вкладеність (Container-in-Container):** Щоб Docker узагалі завівся в LXC, доводиться вмикати прапорець `nesting=1` та `keyctl=1`, а інколи ще й перемикати контейнер у режим **`Privileged`**, що відкриває потенційний вектор виходу на рівень хоста (container escape).
3. **Нюанси з NFS/SMB томами:** Якщо ви зберігаєте медіатеку або бекапи на TrueNAS, всередині безпечного *unprivileged* LXC ви не зможете просто прописати `mount -t nfs` — ядро це заблокує. Доведеться монтувати шару на самому хості Proxmox і прокидати її всередину через bind mount.
4. **Чистота обслуговування:** Коли Docker розростається і вам доводиться чистити [переповнений `/var/lib/docker/overlay2`](/posts/docker-disk-cleanup-overlay2-storage-guide/) або експериментувати з новими версіями `dockerd`, набагато спокійніше робити це всередині ізольованої VM, зробивши попередньо миттєвий снапшот за 2 секунди.

### Золотий стандарт архітектури для домашнього міні-ПК

Замість того щоб обирати «тільки LXC» або «тільки VM», найкраще працює **гібридний підхід**:

* **Unprivileged LXC** — для легких системних сервісів, які мають працювати 24/7 з мінімальною затримкою, та медіасерверів із транскодингом:
  * `AdGuard Home` (DNS);
  * `Tailscale` (Subnet Router / Exit Node);
  * `Jellyfin` або `Plex` (бо LXC дає ідеальний спільний доступ до Intel QuickSync!).
* **Одна чиста KVM VM (Ubuntu 24.04 LTS / Debian 12 + Docker)** — для всього вашого основного стеку Docker Compose:
  * `Nginx Proxy Manager`, `Vaultwarden`, `Grafana + Prometheus`, `CouchDB`, `Umami`, `Homepage`, `Uptime Kuma`, `Tuya Dashboard` тощо.

Так ви витрачаєте всього ~430 МБ на одну-єдину стабільну Docker-машину, отримуєте залізобетонну надійність оновлень, і при цьому критична мережа (DNS + VPN) живе в окремих надлегких LXC-контейнерах і взагалі не залежить від перезавантажень Docker.

---

## 3. Практика №1: піднімаємо AdGuard Home в LXC на ~60 МБ RAM

Перенесемо найважливіший сервіс домашньої мережі — DNS-блокувальник реклами — в окремий мікроконтейнер.

### Крок 1. Створення Unprivileged LXC
1. У веб-інтерфейсі Proxmox завантажте шаблон ОС: `local (pve) → CT Templates → Templates → debian-12-standard` → **Download**.
2. Натисніть **Create CT** у правому верхньому куті та виставте параметри:
   * **General:** Hostname `adguard-dns`, обов'язково залиште галочку **`Unprivileged container`**.
   * **Template:** `debian-12-standard`.
   * **Disks:** `4 GiB` (більш ніж достатньо з запасом під логи запитів).
   * **CPU:** `1 core`.
   * **Memory:** `256 MiB` (Swap: `256 MiB`) — реально AdGuard із Debian буде споживати близько **55–70 MiB RAM**!
   * **Network:** задайте **статичний IP** у вашій підмережі (наприклад, `192.168.50.53/24`) та Gateway вашого роутера (`192.168.50.1`).
   * **DNS:** для самого контейнера вкажіть зовнішній резервний DNS (`1.1.1.1`), щоб він міг оновлюватися, навіть якщо сам AdGuard ще не запущений.

### Крок 2. Налаштування пріоритету автозапуску
Одразу після створення контейнера перейдіть у **`CT → Options → Start/Shutdown order`**:
* **Start at boot:** `Yes`
* **Start/Shutdown order:** `1` *(DNS завжди має підніматися найпершим після відновлення електроенергії!)*

### Крок 3. Встановлення AdGuard Home
Запустіть контейнер, відкрийте його **Console** і виконайте базову підготовку та офіційний інсталятор:

```bash
apt update && apt upgrade -y
apt install -y curl ca-certificates

# Офіційний скрипт встановлення AdGuard Home
curl -s -S -L https://raw.githubusercontent.com/AdguardTeam/AdGuardHome/master/scripts/install.sh | sh -s -- -v
```

За 30 секунд майстер налаштування відкриється за адресою `http://<IP_контейнера>:3000`. Задайте інтерфейс прослуховування, адмін-пароль, і ви отримаєте автономний DNS-сервер, який:
* стартує за **2 секунди**;
* споживає **~60 МБ RAM** і **0.1% CPU**;
* створює повний резервний архів на TrueNAS за 3 секунди (розміром ~150 МБ).

> [!TIP]
> **А як щодо Proxmox VE Helper-Scripts?**  
> У спільноті дуже популярні скрипти автоматизації (`community-scripts.github.io/ProxmoxVE`), які дозволяють розгорнути той самий AdGuard Home, Tailscale чи Jellyfin однією командою в консолі Proxmox. Це справді зручний інструмент, але гарна інженерна звичка — **завжди переглядати код скрипта на GitHub**, перш ніж запускати його з правами `root` на головному хості гіпервізора.

---

## 4. Практика №2: прокидаємо Intel QuickSync (UHD 630 / N100) у Proxmox без болю

Однією з головних причин покупки корпоративного міні-ПК на кшталт **HP EliteDesk 800 G4 (Intel i5-8500 / UHD 630)** або неттопа на **Intel N100** є апаратне транскодування відео **Intel QuickSync Video (QSV)**. Воно дозволяє на льоту перекодовувати важкі 4K HDR HEVC (10-bit) фільми для смартфона чи планшета з навантаженням на процесор менше 10%.

І саме тут LXC-контейнери розкривають свою головну суперсилу:

![Схема прокидання Intel QuickSync iGPU у Proxmox VE для LXC та VM](/assets/img/posts/proxmox-intel-quicksync-passthrough-diagram.jpg)
_Мал. 2. Порівняння способів доступу до Intel QuickSync: спільний Bind Mount у LXC проти монопольного VFIO PCIe Passthrough у VM_

Якщо прокидати вбудовану графіку у звичайну **VM через PCIe Passthrough (VFIO)**, відеоядро повністю відбирається у хоста і віддається **тільки одній віртуалці**. Якщо ж прокинути пристрій `/dev/dri` в **Unprivileged LXC**, один і той самий чип **Intel UHD 630** зможе одночасно обслуговувати і **Jellyfin/Plex**, і розпізнавання/транскодування відео в **Immich** чи **PhotoPrism**!

У сучасних версіях **Proxmox VE 8.1+ та Proxmox VE 9** більше не потрібно вручну рахувати магічні номери `lxc.cgroup2.devices.allow: c 226:128 rwm`. Усе робиться набагато чистіше й надійніше!

### Крок 1. Перевіряємо пристрій на хості Proxmox
Відкрийте Shell на самому вузлі `pve` і перевірте, що ядро Linux бачить відеоядро Intel (`i915`):

```bash
ls -la /dev/dri
```

Ви повинні побачити приблизно такий вивід:
```text
drwxr-xr-x  3 root root        100 Dec  1 09:10 .
drwxr-xr-x 18 root root       4100 Dec  1 09:10 ..
drwxr-xr-x  2 root root         80 Dec  1 09:10 by-path
crw-rw----  1 root video  226,   0 Dec  1 09:10 card0
crw-rw----  1 root render 226, 128 Dec  1 09:10 renderD128
```

Запам'ятайте дві речі: пристрій рендерингу називається **`/dev/dri/renderD128`** (а іноді ще потрібен `/dev/dri/card0`).

### Крок 2. Дізнаємося GID груп `video` та `render` усередині LXC
Створіть або відкрийте ваш **Unprivileged LXC** (наприклад, із ID `102`, де житиме Jellyfin на Debian 12 / Ubuntu 24.04) і виконайте всередині нього:

```bash
getent group video render
```

Приклад виводу всередині контейнера:
```text
video:x:44:
render:x:104:
```
*(У різних версіях Debian/Ubuntu номер групи `render` може бути `104`, `105` або `993` — важливо взяти саме те число, яке показав ваш контейнер!)*

### Крок 3. Додаємо Device Passthrough у Proxmox
Зупиніть контейнер `102`. Тепер ви можете додати пристрої прямо у веб-інтерфейсі Proxmox: **`CT 102 → Resources → Add → Device Passthrough`** (або додати 2 рядки в кінець файлу `/etc/pve/lxc/102.conf` на хості Proxmox):

```ini
dev0: /dev/dri/card0,gid=44
dev1: /dev/dri/renderD128,gid=104
```

Ось і вся магія! Сучасний Proxmox сам коректно змапить права доступу та cgroup-дозволи для непривілейованого контейнера — без жодних дірок у безпеці!

### Крок 4. Встановлюємо драйвери й перевіряємо апаратне прискорення
Запустіть контейнер `102`, зайдіть у його консоль, додайте користувача застосунку (наприклад, `jellyfin`) у групи `render` та `video`, і встановіть актуальні драйвери Intel Media Driver:

```bash
apt update
apt install -y intel-media-va-driver-non-free vainfo

# Якщо це Jellyfin:
usermod -aG render,video jellyfin
systemctl restart jellyfin
```

Тепер запускаємо тест:
```bash
vainfo --display drm --device /dev/dri/renderD128
```

Якщо все зроблено правильно, ви побачите перелік підтримуваних профілів кодування та декодування:
```text
vainfo: Driver version: Intel iHD driver for Intel(R) Gen Graphics
VAProfileH264Main               : VAEntrypointVLD
VAProfileH264Main               : VAEntrypointEncSliceLP
VAProfileHEVCMain               : VAEntrypointVLD
VAProfileHEVCMain10             : VAEntrypointVLD
VAProfileHEVCMain10             : VAEntrypointEncSliceLP
VAProfileVP9Profile2            : VAEntrypointVLD
```

Бачите **`VAProfileHEVCMain10`**? Це означає, що ваш 10-бітний 4K HEVC QuickSync повністю готовий до роботи! Залишається в налаштуваннях Jellyfin (`Dashboard → Playback → Transcoding`) вибрати **Intel QuickSync (QSV)**, увімкнути апаратне декодування H264 / HEVC / HEVC 10bit і зберегти.

> [!TIP]
> **Як переконатися на 100%, що відео декодується саме на GPU, а не на CPU?**  
> Поставте на хості Proxmox пакет `intel-gpu-tools` і під час запуску фільму в Jellyfin виконайте:
> ```bash
> apt install -y intel-gpu-tools
> intel_gpu_top
> ```
> У колонці **`Video`** (або **`Render/3D`**) одразу з'явиться активне навантаження 20–60%, тоді як завантаження ядер CPU залишиться на рівні спокійних 5–8%!

---

## 5. Три хитрощі Proxmox, які заощадять години дебагу

### 1. Як підключити медіатеку TrueNAS (NFS) в Unprivileged LXC
Якщо ви спробуєте змонтувати NFS-шару з фільмами прямо всередині непривілейованого LXC через `mount`, отримаєте помилку `mount.nfs: Operation not permitted`. Це нормальна захисна поведінка ядра.

Правильний шлях (Best Practice):
1. Монтуємо NFS-шару TrueNAS на самому **хості Proxmox** через `Datacenter → Storage → Add → NFS` (наприклад, з ID `truenas-media`, який автоматично з'явиться за шляхом `/mnt/pve/truenas-media`) або через `/etc/fstab` хоста.
2. Прокидаємо цю теку всередину LXC `102` однією командою в консолі Proxmox:
   ```bash
   pct set 102 -mp0 /mnt/pve/truenas-media,mp=/mnt/media,ro=1
   ```
   *(Прапорець `ro=1` монтує медіатеку в режимі **тільки для читання** — ідеальний захист від випадкового видалення фільмів чи фото з боку медіасервера!)*

### 2. Логічний порядок завантаження (`Startup Order`)
Коли після блекауту повертається живлення, ваші сервіси мають прокидатися в чіткій послідовності, щоб контейнери не падали через відсутній DNS:
* **Order 1:** `AdGuard Home` (LXC) — `Startup delay: 5s`.
* **Order 2:** `Tailscale` (LXC) — `Startup delay: 5s`.
* **Order 3:** `Docker Host` (Ubuntu VM) — `Startup delay: 15s`.
* **Order 4:** `Jellyfin` (LXC) — чекає, поки TrueNAS підніме мережеві шари.

### 3. Режим бекапу `Snapshot` + стиснення `ZSTD`
У `Datacenter → Backup` створіть нічний розклад резервного копіювання на ваш NFS-датасет TrueNAS із параметрами:
* **Compression:** `ZSTD (fast and good)` — найкращий баланс швидкості та розміру архіву.
* **Mode:** `Snapshot` — робить бекапи без жодної зупинки сервісів (для VM потрібен встановлений `qemu-guest-agent`, який ми налаштували у попередній статті).
* **Retention:** наприклад, `Keep Last: 5` або `Keep Daily: 7, Keep Weekly: 4` — так диски TrueNAS ніколи не переповняться старими копіями.

---

## Підсумки: коротка шпаргалка розподілу сервісів

Щоб не сумніватися кожного разу, коли захочеться додати новий self-hosted інструмент у свій Homelab, тримайте просту матрицю рішень:

| Тип сервісу | Куди ставимо | Чому саме туди |
| :--- | :--- | :--- |
| **AdGuard Home / Pi-hole** | **Unprivileged LXC** | 60 МБ RAM, старт за 2 сек, незалежність від Docker VM |
| **Tailscale / Cloudflared** | **Unprivileged LXC** | Мінімальний footprint, завжди доступний тунель до LAN |
| **Jellyfin / Plex** | **Unprivileged LXC** | Легкий спільний доступ до Intel QuickSync `/dev/dri` |
| **Nginx Proxy Manager, Vaultwarden, Grafana, Umami, CouchDB, Immich** | **Ubuntu KVM VM + Docker** | Офіційна рекомендація Proxmox, повна ізоляція, безпечні оновлення ядра, прості бекапи |
| **Експерименти з новими ОС / тестування** | **KVM VM** | Снапшоти за 2 секунди, легкий відкат, повна безпека для хоста |

Саме поєднання надлегких **LXC-контейнерів** для інфраструктури й медіа з однією акуратною **KVM VM** під Docker Compose перетворює звичайний 1-літровий корпоративний міні-ПК на безвідмовну домашню хмару корпоративного рівня!
