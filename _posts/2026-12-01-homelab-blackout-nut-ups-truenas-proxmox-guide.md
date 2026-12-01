---
title: "Безпечний Homelab у блекаут: налаштовуємо NUT (Network UPS Tools) для TrueNAS та Proxmox"
date: 2026-12-01 14:00:00 +0200
categories: [homelab, devops]
tags: [nut, ups, proxmox, truenas, homelab, blackout, linux, zfs, monitoring, self-hosted]
image:
  path: /assets/img/posts/homelab-blackout-nut-ups-cover.jpg
  alt: Захист Homelab під час блекауту — ДБЖ (UPS) та NUT для безпечного вимкнення TrueNAS та Proxmox VE
alt_lang_url: /posts/homelab-blackout-nut-ups-truenas-proxmox-guide-en/
---

[🇬🇧 Read this article in English](/posts/homelab-blackout-nut-ups-truenas-proxmox-guide-en/)

---

Це фінальна, третя частина нашої серії про побудову відмовостійкої домашньої лабораторії. У [першій статті](/posts/homelab-separation-truenas-proxmox-minipc-guide/) ми розділили сховище **TrueNAS SCALE** та обчислення на 1-літровому міні-ПК із **Proxmox VE**, а у [другій](/posts/proxmox-lxc-vs-vm-docker-quicksync-guide/) — грамотно розклали сервіси по LXC-контейнерах і VM.

Але в українських зимових реаліях є ще один критичний фактор, здатний за секунду зіпсувати навіть ідеальну архітектуру: **раптове відключення електроенергії**.

Звісно, файлова система **ZFS** у TrueNAS має механізм Copy-on-Write і набагато стійкіша за класичні ext4/NTFS, але раптове знеструмлення під час запису все одно загрожує пошкодженням баз даних у Docker (`PostgreSQL`, `SQLite`, `MariaDB`), битими індексами в Immich/PhotoPrism і прискореним зносом жорстких дисків.

Звичайний ДБЖ (UPS) вирішує проблему лише на 20–40 хвилин. А далі батарея сідає — і сервери все одно жорстко вирубаються, якщо ніхто не встиг вимкнути їх вручну. І тут виникає головне питання: **як змусити один ДБЖ із єдиним USB-кабелем красиво й автоматично вимкнути одразу кілька серверів — і TrueNAS, і Proxmox?**

Відповідь — **NUT (Network UPS Tools)**. Сьогодні налаштуємо розумну схему **поетапного вимкнення (Staged Shutdown)**, яка продовжить автономність вашої домашньої мережі в рази, захистить ZFS та миттєво надішле алерт у Telegram або ntfy.

![Архітектура NUT Master та Slave для кількох серверів у Homelab](/assets/img/posts/nut-ups-master-slave-architecture.jpg)
_Мал. 1. Архітектура NUT (Network UPS Tools): один USB-кабель від ДБЖ керує безпечним вимкненням усього Homelab по локальній мережі_

---

## 1. Головна архітектурна хитрість: кого призначити NUT Master?

У NUT є дві ролі:
* **NUT Server (`Primary` / `Master`)** — машина, до якої фізично підключений USB-кабель від ДБЖ. Вона читає телеметрію батареї та роздає її по локальній мережі на порт `TCP 3493`.
* **NUT Client (`Secondary` / `Slave`)** — усі інші сервери в мережі, які живляться від цього ж ДБЖ і слухають команди від Master-вузла.

Перша інтуїтивна думка — підключити USB-кабель від ДБЖ до **TrueNAS**, бо там є готовий перемикач у вебінтерфейсі. **Але для реалій тривалих блекаутів це не найкращий варіант!**

Погляньте на енергоспоживання нашої зв'язки:
* **TrueNAS на старому системнику + 3–4 HDD:** бере **55–70 Вт**.
* **Міні-ПК із Proxmox VE (AdGuard Home, Tailscale, моніторинг):** бере всього **8–12 Вт**.

Якщо зробити **NUT Master саме на Proxmox Mini-PC**, а **TrueNAS налаштувати як NUT Slave**, ми отримуємо магію **поетапного вимкнення**:

![Таймлайн поетапного безпечного вимкнення Homelab при блекауті](/assets/img/posts/homelab-blackout-shutdown-timeline.jpg)
_Мал. 2. Сценарій Staged Shutdown: важкий TrueNAS вимикається через 5 хвилин, віддаючи всю батарею ДБЖ міні-ПК і роутеру_

1. **00:00 — Зникло світло (`ONBATT`):** ДБЖ переходить на батарею, а Proxmox за секунду шле повідомлення в Telegram / ntfy.
2. **00:05 — Вимкнення TrueNAS:** Якщо за 5 хвилин світло не повернулося (це не коротке миготіння), **TrueNAS (Slave)** сам чисто скидає ZFS-кеш, паркує головки дисків і вимикається. Це миттєво знімає **~80% навантаження з ДБЖ**!
3. **00:05 → 01:30+ — Автономна робота критичних сервісів:** Міні-ПК на Proxmox (10 Вт) і роутер спокійно працюють на залишку батареї ще годину-дві — інтернет, DNS та VPN у квартирі продовжують жити.
4. **20% заряду (`LOWBATT`):** Коли батарея доходить до критичного порогу, Proxmox коректно зупиняє всі VM (через `qemu-guest-agent`) та LXC-контейнери і безпечно вимикається сам.

Жодного втраченого байта, максимум автономності!

---

## 2. Крок 1: Налаштовуємо NUT Master на хості Proxmox VE

Підключаємо USB-кабель від вашого ДБЖ (APC, Eaton, CyberPower, Powercom тощо) до міні-ПК із Proxmox, відкриваємо Shell вузла `pve` і встановлюємо пакети NUT:

```bash
apt update && apt install -y nut nut-client nut-server
```

### Знаходимо драйвер вашого ДБЖ
Запустіть вбудований сканер USB-пристроїв:

```bash
nut-scanner -U
```

Для переважної більшості сучасних ДБЖ із USB-портом (APC Back-UPS/Smart-UPS, Eaton, CyberPower) ви побачите драйвер **`usbhid-ups`** (а для частини бюджетних моделей Powercom/Mustek/Ippon — `nutdrv_qx` або `blazer_usb`). Приклад виводу:

```ini
[nutdev1]
        driver = "usbhid-ups"
        port = "auto"
        vendorid = "051D"
        productid = "0002"
        desc = "American Power Conversion Back-UPS"
```

### Конфігуруємо 5 файлів у `/etc/nut/`

**1. `/etc/nut/nut.conf`** — вмикаємо режим мережевого сервера:
```ini
MODE=netserver
```

**2. `/etc/nut/ups.conf`** — описуємо наш ДБЖ і задаємо комфортний поріг вимкнення (наприклад, 20% заряду або 5 хвилин залишку):
```ini
[myups]
    driver = usbhid-ups
    port = auto
    desc = "Homelab Main UPS"
    ignorelb
    override.battery.charge.low = 20
    override.battery.runtime.low = 300
```
*(Директива `ignorelb` дозволяє Proxmox орієнтуватися саме на ваші безпечні пороги `20%` / `300 сек`, а не чекати, поки сам ДБЖ закричить про повний розряд на 5%.)*

**3. `/etc/nut/upsd.conf`** — дозволяємо підключення з локальної мережі (для TrueNAS):
```ini
LISTEN 127.0.0.1 3493
LISTEN 0.0.0.0 3493
```
*(Для додаткової безпеки замість `0.0.0.0` можна вказати конкретну локальну IP-адресу вашого Proxmox, наприклад `LISTEN 192.168.50.10 3493`.)*

**4. `/etc/nut/upsd.users`** — створюємо облікові записи для локального Master і віддаленого TrueNAS Slave:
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
*(Примітка: у свіжих версіях NUT 2.8+ у Debian 12/13 використовуються терміни `primary` та `secondary`, але старі `master`/`slave` теж підтримуються для сумісності).*

**5. `/etc/nut/upsmon.conf`** — налаштовуємо моніторинг, скрипт сповіщень та команду вимкнення:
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

### Запускаємо та перевіряємо телеметрію
Виставляємо правильні права на конфіги (бо там лежать паролі) і перезапускаємо сервіси:

```bash
chown root:nut /etc/nut/*.conf /etc/nut/upsd.users
chmod 640 /etc/nut/*.conf /etc/nut/upsd.users

systemctl enable --now nut-driver.target nut-server nut-client
systemctl restart nut-server nut-client
```

Тепер перевіряємо, чи бачить Proxmox батарею:
```bash
upsc myups@localhost
```

Якщо все зроблено правильно, термінал видасть детальну телеметрію вашого ДБЖ:
```text
battery.charge: 100
battery.charge.low: 20
battery.runtime: 2840
input.voltage: 228.0
ups.load: 14
ups.status: OL
```
Статус **`OL`** означає *Online* (живлення від мережі). При переході на батарею він зміниться на **`OB`** (*On Battery*), а при критичному розряді — на **`OB LB`** (*On Battery + Low Battery*).

---

## 3. Крок 2: Підключаємо TrueNAS SCALE як NUT Slave

Тепер налаштуємо **TrueNAS** так, щоб він слухав Proxmox по локальній мережі й красиво вимикався вже через **5 хвилин** після початку блекауту, економлячи батарею.

У веб-інтерфейсі TrueNAS SCALE відкрийте **`System → Services → UPS`** (натисніть іконку налаштувань/олівця) і заповніть поля:

* **UPS Mode:** `Slave`
* **Identifier:** `myups` *(має літера в літеру збігатися з назвою в квадратних дужках у `/etc/nut/ups.conf`!)*
* **Remote Host:** IP-адреса вашого Proxmox (наприклад, `192.168.50.10`)
* **Remote Port:** `3493`
* **Shutdown Mode:** **`UPS goes on battery`** *(саме це вмикає таймер для поетапного вимкнення!)*
* **Shutdown Timer:** **`300`** *(300 секунд = 5 хвилин; якщо світло просто «блимнуло» на хвилину, TrueNAS скасує вимкнення й продовжить роботу)*
* **Monitor User:** `truenas_slave`
* **Monitor Password:** `SuperStrongSlavePass`

Збережіть налаштування, активуйте перемикач **`Start Automatically`** і запустіть сервіс `UPS`.

Перевірити зв'язок можна прямо в Shell TrueNAS тією ж командою:
```bash
upsc myups@192.168.50.10
```
Якщо бачите відсоток заряду батареї — вітаю, TrueNAS тепер під надійним захистом!

---

## 4. Крок 3: Миттєві сповіщення в Telegram або ntfy

Коли світло зникає, поки вас немає вдома, хочеться дізнатися про це за 2 секунди, а не через пів дня. Якщо ви вже розгорнули систему сповіщень за [нашим гайдом про Telegram та ntfy](/posts/server-alerts-telegram-ntfy-docker/), додамо простий скрипт `/etc/nut/notify.sh` на хості Proxmox:

```bash
cat << 'EOF' > /etc/nut/notify.sh
#!/bin/bash

UPS_NAME="myups@localhost"
CHARGE=$(upsc "$UPS_NAME" battery.charge 2>/dev/null || echo "N/A")
RUNTIME_SEC=$(upsc "$UPS_NAME" battery.runtime 2>/dev/null || echo "0")
RUNTIME_MIN=$((RUNTIME_SEC / 60))
LOAD=$(upsc "$UPS_NAME" ups.load 2>/dev/null || echo "N/A")

MESSAGE="⚡ Homelab UPS [$NOTIFYTYPE]
Подія: $*
🔋 Заряд: ${CHARGE}% (~${RUNTIME_MIN} хв)
📊 Навантаження: ${LOAD}%"

# Варіант 1: Відправка в ntfy (найпростіший)
# curl -s -H "Title: Proxmox UPS Alert" -H "Priority: high" -d "$MESSAGE" https://ntfy.sh/your-secret-topic

# Варіант 2: Відправка в Telegram Bot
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
> Не забудьте підключити ваш **домашній роутер** (і ONU-термінал оптоволокна провайдера!) до того ж ДБЖ або окремого міні-ДБЖ 12V. Інакше Proxmox сформує алерт, але просто не зможе достукатися до серверів Telegram через вимкнений роутер!

---

## 5. Життєві нюанси українських блекаутів (BIOS, тест та EcoFlow)

### 1. Правильне налаштування BIOS (`Restore on AC Power Loss`)
Коли електрика повертається, обидва сервери мають поводитися розумно:
* **На міні-ПК Proxmox (`HP EliteDesk` / `Lenovo` / `Dell`):** у BIOS виставте `After Power Loss → Power On`. Щойно напруга з'явиться, міні-ПК автоматично стартане, підніме AdGuard Home (`Order 1`), Tailscale (`Order 2`) і Docker VM (`Order 3`).
* **На TrueNAS із механічними HDD:** тут варто подумати! Якщо у вашому районі після відключень напруга часто «скаче» або світло дають на 5 хвилин і знову вимикають, постійна розкрутка шпинделів HDD шкодить дискам. Краще виставити в BIOS TrueNAS **`Stay Off`** (залишатися вимкненим), натомість увімкнути **Wake-on-LAN (WoL)**. Тоді ви зможете розбудити NAS в один клік із Proxmox або зі смартфона через Tailscale, коли переконаєтеся, що світло дали стабільно.

### 2. Як перевірити, що все працює, НЕ висмикуючи вилку з розетки
1. Перевірте проходження алертів: просто вимкніть живлення ДБЖ на 20 секунд (переконайтеся, що прийшло повідомлення `ONBATT`, а після ввімкнення — `ONLINE`).
2. Щоб перевірити повний бойовий сценарій примусового вимкнення (`Forced Shutdown`), виконайте на Proxmox:
   ```bash
   upsmon -c fsd
   ```
   Ця команда імітує критичний розряд батареї: NUT розішле сигнал усім підключеним клієнтам і запустить реальне коректне вимкнення віртуалок і хоста.

### 3. А що робити, якщо замість ДБЖ стоїть EcoFlow / Bluetti?
Портативні зарядні станції на **LiFePO4** — фантастична річ для багатогодинних блекаутів, але в них є нюанс: переважна більшість із них **не підтримує стандартний протокол USB HID для NUT**.
* Якщо у вас стоїть зв'язка **«Зарядна станція (220V) → Класичний ДБЖ → Сервери»**, то коли розрядиться зарядна станція, живлення підхопить ДБЖ і саме тоді NUT безпечно вимкне TrueNAS і Proxmox!
* Для станцій **EcoFlow** також існують сторонні інтеграції через Home Assistant / MQTT API, які можуть читати відсоток заряду по Wi-Fi та викликати вимкнення серверів по SSH, але класичний USB-ДБЖ із NUT залишається найнадійнішим, бо працює повністю локально без жодної залежності від хмари.

---

## Підсумки

Тепер ваш Homelab повністю завершений як єдина інженерна система:
1. **Сховище відокремлене від обчислень** — TrueNAS займається ZFS, а 10-ватний міні-ПК із Proxmox тримає мережу 24/7.
2. **Сервіси розкладені оптимально** — AdGuard у легкому LXC, Docker у стабільній VM, медіа з QuickSync.
3. **Захист від блекаутів автоматизований** — при зникненні світла важкий NAS сам вимикається за 5 хвилин, міні-ПК максимально довго тримає домашній інтернет і VPN, а при критичному заряді все м'яко паркується без втрати даних.

Спокійної зими, стабільного аптайму і нуль битих баз даних! ⚡
