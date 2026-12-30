---
title: "Caddy проти Nginx Proxy Manager проти Traefik (та Pangolin): повний гід із вибору Reverse Proxy для VPS і Homelab у 2027"
date: 2026-12-30 09:50:00 +0200
categories: [devops, homelab]
tags: [reverse-proxy, caddy, nginx-proxy-manager, traefik, pangolin, docker, ssl, homelab, vps, self-hosted]
image:
  path: /assets/img/posts/reverse-proxy-showdown-2027-cover.jpg
  alt: Порівняння сучасних Reverse Proxy у 2027 році — Caddy, Nginx Proxy Manager, Traefik та Pangolin
alt_lang_url: /posts/caddy-vs-nginx-proxy-manager-traefik-pangolin-2027-guide-en/
---

[🇬🇧 Read this article in English](/posts/caddy-vs-nginx-proxy-manager-traefik-pangolin-2027-guide-en/)

---

Рано чи пізно кожен власник домашнього сервера чи VPS стикається з одним і тим самим питанням: на сервері вже крутиться десяток Docker-контейнерів (`:8096`, `:2283`, `:5001`, `:8000`), запам'ятовувати порти неможливо, а браузер свариться на відсутність HTTPS. Потрібен **Reverse Proxy** — єдина точка входу, яка приймає трафік на порти `80/443`, автоматично випускає SSL-сертифікати Let's Encrypt і направляє кожен субдомен на потрібний контейнер.

Але у 2027 році вибір уже не зводиться до старого «Nginx чи Apache». На арені зійшлися чотири абсолютно різні за філософією лідери: **Nginx Proxy Manager (NPM)**, **Caddy**, **Traefik** та головний прорив останніх років — **Pangolin** (self-hosted альтернатива Cloudflare Tunnel на базі WireGuard).

У цьому детальному гіді чесно порівняємо всі чотири варіанти, покажемо реальні мінімальні конфіги для кожного і допоможемо за 5 хвилин обрати ідеальний проксі саме під вашу задачу — чи то один VPS, чи локальний Homelab, чи доступ із-за провайдерського CGNAT.

---

## 1. Головне порівняння 2027: NPM vs Caddy vs Traefik vs Pangolin

Усі чотири інструменти вміють автоматично отримувати й поновлювати сертифікати **Let's Encrypt** і працюють із Docker. Але підхід до налаштування та цільові сценарії в них кардинально відрізняються:

![Порівняння Reverse Proxy 2027: Nginx Proxy Manager проти Caddy проти Traefik проти Pangolin](/assets/img/posts/reverse-proxy-2027-comparison-matrix.jpg)
_Мал. 1. Чотири філософії сучасного Reverse Proxy: візуальний GUI (NPM), 3-рядковий Caddyfile, автодискавері через мітки Docker (Traefik) та тунельований Zero-Trust проксі (Pangolin)_

| Критерій | Nginx Proxy Manager | Caddy | Traefik | Pangolin |
| :--- | :--- | :--- | :--- | :--- |
| **Спосіб налаштування** | Візуальний Web UI | Текстовий `Caddyfile` | Docker-мітки (`labels:`) | Web UI + WireGuard-тунель |
| **Поріг входу** | **Найнижчий (5 хв)** | Дуже низький (3 рядки) | Середній (YAML/мітки) | Низький (інтерактивний інсталятор) |
| **Авто-HTTPS (Let's Encrypt)** | Так (у 2 кліки) | **Найкращий із коробки** | Так (через конфіг) | Так (під капотом Traefik) |
| **Контроль у Git (IaC)** | Немає (база SQLite) | **Ідеальний (1 файл)** | **Ідеальний (`compose.yaml`)** | Web UI + конфіги |
| **Вбудована автентифікація (SSO)** | Базовий Access List | Потрібен плагін / Authelia | Потрібен ForwardAuth (Authelia) | **Вбудована SSO, Passkeys, TOTP, RBAC!** |
| **Обхід домашнього CGNAT** | Ні | Ні | Ні | **Так (вбудовані Gerbil + Newt)** |
| **Найкраще підходить для** | Локального Homelab, новачків | VPS, API, чистих конфігів | 20+ динамічних контейнерів | **Публікації Homelab без Cloudflare Tunnel** |

---

## 2. Nginx Proxy Manager — король простоти для локального Homelab

Якщо ви не хочете писати жодного рядка конфігурації й цінуєте зрозумілий вебінтерфейс, **Nginx Proxy Manager** досі поза конкуренцією. Заповнили домен (`jellyfin.home.example.com`), вказали IP та порт сервісу, натиснули галочку *Force SSL* — і за 10 секунд усе працює.

* **Головні плюси:** миттєвий старт, зручний випуск wildcard-сертифікатів `*.home.example.com` для локальної мережі без відкриття 80/443 порту в інтернет (ми детально розбирали це в гайдах про [AdGuard + NPM](/posts/local-domains-adguard-nginx-proxy/) та [DNS Challenge Let's Encrypt](/posts/secure-local-domains-letsencrypt-dns-challenge/)).
* **Головні мінуси:** усі правила заховані у внутрішній базі даних (незручно версіонувати в Git), а при додаванні кожного нового контейнера доводиться заходити в UI вручну.

---

## 3. Caddy — магія трьох рядків для VPS і мінімалістів

Коли розробники, які роками писали 60-рядкові конфіги класичного Nginx, уперше бачать **Caddy**, у них зазвичай одна реакція: *«Зачекайте, і це справді все?!»*

Ось повний, бойовий **`Caddyfile`** із автоматичним випуском HTTPS-сертифіката, автопоновленням, редіректом HTTP → HTTPS та підтримкою HTTP/3 (QUIC):

```caddyfile
app.example.com {
    reverse_proxy it-tools:80
}

docs.example.com {
    reverse_proxy paperless-ngx:8000
}
```

І все! Ніяких `ssl_ciphers`, `certbot` кронів чи `proxy_set_header Upgrade` (WebSockets працюють за замовчуванням!).

**Мінімальний `compose.yaml` для Caddy:**
```yaml
services:
  caddy:
    image: caddy:2-alpine
    container_name: caddy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
      - "443:443/udp"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - ./caddy_data:/data
      - ./caddy_config:/config
    networks:
      - proxy_net

networks:
  proxy_net:
    external: true
```

* **Головні плюси:** мізерне споживання RAM (~25 МБ), один прозорий текстовий файл, який легко зберігати в Git, бездоганна робота з Let's Encrypt і ZeroSSL.
* **Головні мінуси:** для локальних DNS Challenge (наприклад, Cloudflare DNS) потрібен кастомний образ із плагіном `caddy-dns/cloudflare`, а також немає вбудованого Web UI.

---

## 4. Traefik — автопілот для великих Docker-стеків

Якщо у вас 25–40 контейнерів і ви постійно щось піднімаєте й видаляєте, ручне додавання кожного сервісу в NPM чи Caddy швидко набридає. **Traefik** читає сокет Docker і **сам автоматично створює маршрути та випускає SSL**, щойно бачить спеціальні `labels:` у вашому `compose.yaml`:

```yaml
services:
  vaultwarden:
    image: vaultwarden/server:latest
    restart: unless-stopped
    networks:
      - proxy_net
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.vault.rule=Host(`vault.example.com`)"
      - "traefik.http.routers.vault.entrypoints=websecure"
      - "traefik.http.routers.vault.tls.certresolver=letsencrypt"
      - "traefik.http.services.vault.loadbalancer.server.port=80"
```

* **Головні плюси:** повна автоматизація (видалили контейнер — маршрут зник сам; додали — з'явився за секунду без перезавантаження проксі), ідеальна інтеграція з [CrowdSec](/posts/crowdsec-vps-collaborative-security-guide/) та GitOps-менеджерами на кшталт [Komodo](/posts/portainer-vs-dockge-vs-komodo-docker-compose-ui-2027/).
* **Головні мінуси:** найвищий поріг входу на старті (потрібно один раз розібратися в концепції `entrypoints`, `routers`, `middlewares` і `certresolvers`) та доступ до `docker.sock` (для максимальної безпеки варто пускати його через `docker-socket-proxy`).

---

## 5. Pangolin — головний тренд 2026–2027 (self-hosted заміна Cloudflare Tunnel)

Довгий час для публікації домашніх сервісів із-за провайдерського **CGNAT** (без білого IP і без відкриття портів на роутері) було два шляхи: або віддати трафік у [Cloudflare Tunnel](/posts/cloudflare-tunnel-zero-trust-homelab-docker/) (але з обмеженнями на потокове відео та розшифруванням трафіку на серверах Cloudflare), або вручну збирати зв'язку [Rathole / FRP + Nginx](/posts/cgnat-bypass-rathole-frp-reverse-proxy/).

**Pangolin (`fosrl/pangolin`)** закрив цю прогалину на 100%! Це відкритий identity-aware reverse proxy, який об'єднав під одним красивим Web UI усе необхідне:
* **Pangolin** — панель керування та вбудований Zero-Trust захист (SSO, OIDC, Passkeys, TOTP 2FA, тимчасові посилання для гостей!).
* **Traefik** — автоматичний SSL та маршрутизація на вашому дешевому VPS.
* **Gerbil + Newt** — серверний і клієнтський WireGuard-агенти, які автоматично пробивають зашифрований тунель із домашнього міні-ПК на VPS без жодного відкритого порту на домашньому роутері!

![Класичний Reverse Proxy проти тунельованого проксі Pangolin на базі WireGuard](/assets/img/posts/pangolin-vs-classic-reverse-proxy-flow.jpg)
_Мал. 2. Коли обирати класичний проксі (Caddy/NPM/Traefik), а коли тунельований Pangolin для виводу Homelab із-за CGNAT без Cloudflare_

### Швидке розгортання Pangolin на VPS
На чистому Linux VPS (вистачить тарифу 1 vCPU / 1–2 GB RAM за 4 €) офіційний інсталятор розгортає всю зв'язку (`pangolin` + `traefik` + `gerbil`) за 3 хвилини:

```bash
curl -fsSL https://static.pangolin.net/get-installer.sh | bash
sudo ./installer
```
Після запуску в адмінці створюєте новий *Site* для вашого Homelab — і отримуєте готовий рядок запуску легкого клієнтського контейнера **`Newt`** для домашнього міні-ПК. Усе: ваш домашній Immich, Jellyfin або робочий дашборд доступний на власному домені під захистом Passkeys/2FA і без жодного посередника!

---

## 6. Короткий чекліст вибору: що ставити саме вам?

Щоб не вагатися, скористайтеся простою матрицею рішень:

1. **Хочете локальні HTTPS-домени вдома без зайвої мороки (у парі з AdGuard Home та [NetBird VPN](/posts/netbird-vs-tailscale-headscale-self-hosted-vpn-guide/))?**  
   → Ставте **Nginx Proxy Manager** (або **Caddy**, якщо любите текстові файли).
2. **Піднімаєте чистий продакшен-VPS для сайту, API або 5–10 Docker-сервісів?**  
   → Ставте **Caddy** — 3 рядки конфігу, нуль головної болі з сертифікатами і максимальна надійність.
3. **Керуєте великим флотом із 20+ контейнерів через GitOps (`Komodo` / GitHub)?**  
   → Ставте **Traefik** — мітки прямо в `compose.yaml` автоматизують усе до нуля ручних кліків.
4. **Потрібно безпечно вивести домашні сервіси в публічний інтернет із-за CGNAT без обмежень Cloudflare Tunnel?**  
   → Ставте **Pangolin** на базовий VPS за 4 € — отримаєте і WireGuard-тунель, і Traefik, і вбудований 2FA/Passkeys вхід!

Який би Reverse Proxy ви не обрали, пам'ятайте про базову гігієну: приберіть секцію `ports:` у внутрішніх контейнерів, з'єднайте їх із проксі через спільну Docker-мережу (як ми розбирали у статті про [Docker + UFW](/posts/docker-bypass-ufw-firewall-vps-security-guide/)) — і ваша інфраструктура буде готова до будь-яких викликів 2027 року.
