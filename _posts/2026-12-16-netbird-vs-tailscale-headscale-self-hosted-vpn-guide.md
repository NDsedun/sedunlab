---
title: "NetBird проти Tailscale (та Headscale): будуємо 100% Open-Source Zero-Trust VPN для Homelab і Docker без прив'язки до хмари"
date: 2026-12-16 15:05:00 +0200
categories: [homelab, security]
tags: [netbird, tailscale, headscale, wireguard, vpn, zero-trust, docker, homelab, self-hosted, networking]
image:
  path: /assets/img/posts/netbird-vs-tailscale-vpn-cover.jpg
  alt: NetBird проти Tailscale та Headscale — відкрита Zero-Trust WireGuard mesh-мережа для Homelab і Docker
alt_lang_url: /posts/netbird-vs-tailscale-headscale-self-hosted-vpn-guide-en/
---

[🇬🇧 Read this article in English](/posts/netbird-vs-tailscale-headscale-self-hosted-vpn-guide-en/)

---

Раніше на блозі ми вже розбирали [Tailscale для Homelab](/posts/tailscale-in-homelab/) — і чесно кажучи, це досі один із найзручніших сервісів у світі. Ставиш клієнт за 30 секунд, і твій домашній міні-ПК за провайдерським CGNAT миттєво доступний зі смартфона без жодного відкритого порту на роутері.

Але рано чи пізно кожен фанат self-hosting ставить собі логічне запитання: **«Якщо весь мій Homelab — відкритий і приватний, чому ключі координації, список вузлів і контроль доступу до моєї домашньої мережі лежать на закритому пропрієтарному хмарному сервері Tailscale?»**

Довгий час єдиною альтернативою був **Headscale** — чудовий мінімалістичний проєкт, але без офіційного вебінтерфейсу й із прив'язкою до клієнтів Tailscale. Та у 2025–2026 роках на перший план увірвався **NetBird** — 100% open-source Zero-Trust VPN на базі ядрового WireGuard, який нарешті зробив self-hosting по-справжньому простим завдяки новій **об'єднаній архітектурі (`netbird-server`)**.

Сьогодні чесно порівняємо **Tailscale vs Headscale vs NetBird**, розберемо, як працює прямий P2P-тунель без хмарних посередників, і за 5 хвилин піднімемо власний self-hosted NetBird на скромному VPS та підключимо до нього Homelab і Docker-контейнери!

---

## 1. Головна битва 2026: Tailscale vs Headscale vs NetBird

Усі три інструменти під капотом використовують **WireGuard** — найшвидший і найсучасніший VPN-протокол у ядрі Linux. Головна різниця між ними полягає в **Control Plane** (хто роздає публічні ключі, пробиває NAT і керує правилами доступу ACL):

![Порівняння Zero-Trust Mesh VPN: Tailscale проти Headscale проти NetBird](/assets/img/posts/netbird-vs-tailscale-headscale-comparison.jpg)
_Мал. 1. Порівняння трьох підходів до Zero-Trust mesh-мережі на базі WireGuard: хмарний SaaS, мінімалістичний Headscale та повноцінний open-source NetBird_

| Критерій | Tailscale | Headscale | NetBird (Self-Hosted) |
| :--- | :--- | :--- | :--- |
| **Ліцензія Control Plane** | Закритий SaaS | 100% Open Source (Go) | **100% Open Source (Go)** |
| **Власний Web UI** | Чудовий (у хмарі) | Немає офіційного (CLI + сторонні UI) | **Потужний офіційний Dashboard із коробки** |
| **Правила доступу (ACL)** | Текстовий JSON-редактор | Текстовий HuJSON / YAML | **Візуальні Zero-Trust політики + групи** |
| **Складність self-hosting** | Неможливо | Мінімальна (1 бінарник ~30 МБ) | **Проста (офіційний `netbird-server` у Docker)** |
| **Вбудований Relay (обхід CGNAT)** | Хмарні сервери DERP | DERP від Tailscale або власний | **Вбудований STUN/Relay прямо в `netbird-server`** |
| **Клієнти (ОС)** | Linux, Win, macOS, iOS, Android, Apple TV | Використовує клієнти Tailscale | **Нативні клієнти Linux, Win, macOS, iOS, Android, Docker** |
| **Постквантовий захист** | Через PSK / налаштування | Через клієнт | **Вбудований Rosenpass (Post-Quantum WireGuard)!** |

> [!TIP]
> **Приємний бонус для параноїків (і читачів нашої статті про [постквантову криптографію 2026](/posts/post-quantum-cryptography-deep-dive-2026-guide/)):** NetBird має **нативну інтеграцію з Rosenpass** — ви буквально однією галочкою (`--enable-rosenpass`) додаєте постквантовий обмін ключами поверх тунелів WireGuard!

---

## 2. Як працює Self-Hosted NetBird (і чому ваш трафік не гальмує через VPS)

Багато новачків бояться піднімати власний VPN-сервер на дешевому VPS за 4 €, думаючи, що весь домашній 4K-трафік Jellyfin чи бекапи TrueNAS підуть через вузький канал VPS.

**Насправді — ні!** NetBird будує справжню **P2P (Peer-to-Peer) mesh-мережу**:

![Архітектура P2P WireGuard Mesh у Self-Hosted NetBird](/assets/img/posts/netbird-wireguard-mesh-architecture.jpg)
_Мал. 2. Принцип роботи NetBird: ваш VPS лише знайомить вузли й пробиває NAT, а основний зашифрований трафік летить напряму P2P_

1. **Крок 1 (Знайомство через ваш VPS):** Ноутбук і домашній міні-ПК Proxmox тримають легке службове з'єднання з вашим **`netbird-server`** на VPS. Сервер обмінюється їхніми публічними ключами WireGuard і допомагає пробити NAT через **STUN** (*hole punching*).
2. **Крок 2 (Прямий тунель P2P):** Щойно вузли «побачили» один одного, трафік летить **напряму між вашим ноутбуком і домашнім сервером** на повній швидкості каналу — в обхід VPS!
3. **Крок 3 (Резервний Relay):** Тільки якщо обидва кінці сидять за найжорсткішим симетричним корпоративним NAT/CGNAT і пряме P2P фізично неможливе, трафік автоматично й зашифровано (E2E WireGuard) іде через вбудований **Relay** на вашому ж VPS — жодних сторонніх хмар!

---

## 3. Сучасний Self-Hosting NetBird у 2026: забудьте про 6 контейнерів і Zitadel!

Якщо ви колись намагалися розгорнути NetBird у 2023–2024 роках, то напевно пам'ятаєте біль: окремий `Zitadel` (який їв купу RAM), окремий `Coturn`, окремі контейнери `Management`, `Signal`, `Relay` та десяток JSON-конфігів.

У сучасних релізах команда NetBird зробила революційне спрощення — **Combined Server (`netbird-server`)**:
* **Management + Signal + Relay + STUN + базова автентифікація** об'єднані в **один легкий контейнер**!
* Увесь стек тепер складається лише з `Traefik` (автоматичний HTTPS Let's Encrypt), `netbird-server` і `dashboard`.
* Для старту вистачить будь-якого базового Linux VPS із **1 vCPU та 2 GB RAM**!

### Що потрібно перед стартом
1. Чистий VPS (Ubuntu 24.04 / Debian 12) із Docker + Docker Compose v2 та утилітами `curl` і `jq`.
2. Домен або субдомен (наприклад, **`netbird.example.com`**) з A-записом на IP вашого VPS.
3. Відкриті у фаєрволі (UFW / хмарна панель) лише **3 порти**:
   ```bash
   sudo ufw allow 80/tcp     # Let's Encrypt HTTP redirect
   sudo ufw allow 443/tcp    # Dashboard, Management, Signal & Relay (HTTPS)
   sudo ufw allow 3478/udp   # STUN / NAT Traversal
   ```

### Розгортання за 3 хвилини
Створіть директорію `/opt/netbird` і запустіть офіційний інсталятор об'єднаного сервера:

```bash
mkdir -p /opt/netbird && cd /opt/netbird
curl -fsSL https://github.com/netbirdio/netbird/releases/latest/download/getting-started.sh | bash
```

Інтерактивний скрипт запитає всього дві речі:
1. Ваш домен (наприклад, `netbird.example.com`).
2. Reverse Proxy — обираємо **`[0] Traefik`** (автоматично випустить і буде поновлювати SSL-сертифікат Let's Encrypt).

На виході ви отримаєте охайну директорію всього з 3 файлами:
```text
/opt/netbird/
├── docker-compose.yml   # Traefik + netbird-server + Dashboard
├── config.yaml          # Єдиний уніфікований конфіг сервера
└── dashboard.env        # Змінні для Web UI
```

Відкрийте **`https://netbird.example.com`** у браузері, створіть обліковий запис адміністратора — і ваш власний Zero-Trust Control Plane уже живий!

---

## 4. Підключаємо Homelab (Proxmox LXC / Ubuntu) та роздаємо домашню підмережу

Найкраще місце для шлюзу NetBird у Homelab — окремий легкий **Unprivileged LXC у Proxmox** (їсть ~40 МБ RAM!) або ваша Docker-віртуалка.

### 1. Згенеруйте Setup Key у Dashboard
У вебінтерфейсі NetBird відкрийте **`Setup Keys → Create Setup Key`**, створіть ключ для серверів (наприклад, із групою `homelab-servers`).

### 2. Встановіть клієнт на сервері Linux (або в Docker!)
**Варіант А — нативно на Ubuntu / Debian (LXC або VM):**
```bash
curl -fsSL https://pkgs.netbird.io/install.sh | sh

# Підключаємося до ВАШОГО власного сервера:
sudo netbird up --management-url https://netbird.example.com --setup-key ВАШ_SETUP_KEY
```

**Варіант Б — прямо в `docker-compose.yml` (суперзручно для ізольованих стеків!):**
```yaml
services:
  netbird:
    image: netbirdio/netbird:latest
    container_name: netbird-client
    restart: unless-stopped
    network_mode: host
    cap_add:
      - NET_ADMIN
      - SYS_ADMIN
      - SYS_RESOURCE
    environment:
      - NB_MANAGEMENT_URL=https://netbird.example.com
      - NB_SETUP_KEY=ВАШ_SETUP_KEY
    volumes:
      - ./netbird-client:/etc/netbird
```

### 3. Прокидаємо всю домашню мережу (`Network Routes`) + Локальний DNS
Саме тут NetBird відчувається як продукт корпоративного рівня:
1. У Dashboard перейдіть у **`Network Routes → Add Route`**:
   * **Network Range:** ваша домашня підмережа (`192.168.50.0/24`).
   * **Routing Peer:** оберіть ваш Homelab-вузол (`proxmox-netbird`).
   * **Distribution Groups:** наприклад, `personal-devices` (ваш ноутбук і телефон).
2. У розділі **`DNS → Nameservers → Add Nameserver`**:
   * Вкажіть IP вашого домашнього **AdGuard Home** (`192.168.50.221`) і прив'яжіть до нього домен пошуку (наприклад, `home.example.com`).

Готово! Тепер зі смартфона в будь-якій точці світу ви відкриваєте `jellyfin.home.example.com`, `pve.home.example.com` чи TrueNAS так, ніби сидите вдома на Wi-Fi — **без жодного відкритого порту на роутері і без жодного стороннього хмарного посередника!**

---

## 5. Кому все ж залишити Tailscale, а кому переходити на NetBird?

Будьмо максимально чесними — ідеального рішення «для всіх» не існує:

* **Залишайте Tailscale, якщо:** у вас немає власного VPS, ви не хочете підтримувати ще один сервер і вам достатньо безкоштовного хмарного плану на 100 пристроїв «поставив і забув».
* **Обирайте Headscale, якщо:** у вас дуже слабкий VPS (на 512 МБ RAM), ви обожнюєте чистий CLI і хочете використовувати офіційні додатки Tailscale (наприклад, на Apple TV).
* **Обирайте Self-Hosted NetBird, якщо:** ви хочете **100% цифровий суверенітет**, гарний офіційний Web UI із візуальними Zero-Trust політиками, простий деплой в одному `netbird-server`, вбудований постквантовий **Rosenpass** і повну відсутність vendor lock-in!

Якщо ви вже маєте недорогий VPS (наприклад, той самий, який ми раніше налаштовували для [обходу CGNAT](/posts/cgnat-bypass-rathole-frp-reverse-proxy/) або [блогу](/posts/fresh-vps-initial-setup-security-checklist/)), підняти на ньому **NetBird** — це 5 хвилин роботи, які назавжди дають вам власну приватну Zero-Trust мережу світового рівня! 🔐🌐
