---
title: "П'ятничний проєкт вихідного дня: 7 легких Self-Hosted сервісів у Docker, які ставляться за 5 хвилин і рятують щодня"
date: 2026-12-04 14:30:00 +0200
categories: [homelab, docker]
tags: [docker, self-hosted, homelab, docker-compose, productivity, stirling-pdf, karakeep, it-tools, actual-budget, memos]
image:
  path: /assets/img/posts/weekend-docker-selfhosted-apps-cover.jpg
  alt: П'ятничний апгрейд Homelab — 7 легких self-hosted Docker-сервісів для щоденних задач на міні-ПК
alt_lang_url: /posts/7-lightweight-self-hosted-docker-apps-weekend-guide-en/
---

[🇬🇧 Read this article in English](/posts/7-lightweight-self-hosted-docker-apps-weekend-guide-en/)

---

П'ятниця — поганий день для ризикованих деплоїв у продакшен, але **ідеальний день**, щоб налити чашку кави чи чаю, відкрити термінал свого домашнього міні-ПК (або невеликого VPS) і розгорнути кілька крутих утиліт, які реально роблять життя простішим уже з понеділка.

Зазвичай після базового сетапу Homelab (AdGuard, Nginx Proxy Manager, моніторинг, медіасервер) у всіх виникає приємна пауза: *«Сервер працює, оперативної пам'яті ще купа, світло є — що б такого корисного ще підняти без тригодинного танцю з бубном?»*

Я зібрав **7 суперлегких, сучасних self-hosted сервісів у Docker**, кожен із яких піднімається за 2–5 хвилин, не вимагає монструозного заліза (увесь стек разом бере менше 750 МБ RAM!) і безжально замінює платні підписки або сумнівні сайти з купою реклами.

![Карта 7 легких self-hosted Docker-сервісів із витратою RAM](/assets/img/posts/7-selfhosted-docker-apps-overview-map.jpg)
_Мал. 1. Огляд стеку вихідного дня: 7 корисних Docker-контейнерів із мінімальним споживанням оперативної пам'яті_

---

## 1. IT-Tools — «швейцарський ніж» айтішника (~15 МБ RAM)

Скільки разів на тиждень вам потрібно швидко розпарсити **JWT-токен**, декодувати **Base64**, порахувати **підмережу IPv4**, згенерувати **UUID / надійний пароль**, відформатувати **JSON/YAML** або перевірити **Cron-вираз**? І щоразу ви йдете в Google і вставляєте робочі дані в перший-ліпший сайт із банерами?

**IT-Tools** — це понад 100 миттєвих утиліт для розробників і сисадмінів в одному ультрашвидкому веб-інтерфейсі. Працює повністю в браузері, без жодних запитів назовні й споживає смішні ~15 МБ RAM (це буквально статика на Nginx).

```yaml
services:
  it-tools:
    image: ghcr.io/corentinth/it-tools:latest
    container_name: it-tools
    restart: unless-stopped
    ports:
      - "8085:80"
```

* **Кому зайде:** кожному, хто працює з кодом, серверами чи мережами. Один раз відкриєте — і більше ніколи не шукатимете «json formatter online».

---

## 2. Stirling-PDF — приватний комбайн для PDF без лімітів (~250 МБ RAM)

Потрібно об'єднати скани паспорта, стиснути договір, прибрати зайву сторінку, поставити підпис або прогнати OCR по фото документа? Завантажувати особисті документи на безкоштовні онлайн-сервіси на кшталт iLovePDF — погана ідея з точки зору приватності.

**Stirling-PDF** — це локальний веб-аналог Adobe Acrobat Pro із десятками операцій (merge, split, compress, OCR, конвертація в Word/зображення, шифрування паролем). Усі файли обробляються виключно на вашому сервері й миттєво видаляються після завантаження.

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
      - LANGS=uk_UA,en_US
    volumes:
      - ./stirling/tessdata:/usr/share/tessdata
      - ./stirling/configs:/configs
```

> [!TIP]
> Зверніть увагу на назву образу: у старих гайдах ще трапляється застарілий `frooodle/s-pdf`, але офіційний актуальний образ тепер — **`stirlingtools/stirling-pdf:latest`**.

---

## 3. Karakeep (колишній Hoarder) — розумні закладки з AI-тегами (~180 МБ RAM)

Один із найгучніших self-hosted хітів останніх років! Якщо ви теж зберігаєте корисні статті, GitHub-репозиторії, рецепти та посилання в «Збереженому» Telegram (де потім неможливо нічого знайти), **Karakeep** (раніше відомий як *Hoarder*) змінить ваше життя.

Що він вміє:
* Зберігає закладки, нотатки, скріншоти та **повну офлайн-копію вебсторінки** (навіть якщо сайт згодом видалять!).
* Має чудові мобільні додатки для iOS/Android та розширення для браузера.
* **Головна фішка:** автоматично генерує теги та короткі саммарі через OpenAI API **або вашу [локальну Ollama](/posts/local-ai-ollama-open-webui-docker/)**!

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
      - NEXTAUTH_SECRET=Згенеруйте_випадковий_рядок_openssl_rand_base64_36
      - MEILI_MASTER_KEY=Згенеруйте_ключ_meilisearch
      - NEXTAUTH_URL=http://localhost:3000
      # Опціонально — локальний AI без підписок:
      # - OLLAMA_BASE_URL=http://IP_вашої_Ollama:11434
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
      - MEILI_MASTER_KEY=Згенеруйте_ключ_meilisearch
    volumes:
      - ./karakeep/meili:/meili_data
```

---

## 4. PairDrop — локальний AirDrop між Android, Windows, iPhone та Linux (~40 МБ RAM)

Перекинути 2-гігабайтне відео з iPhone на Windows-ПК або фотографії з Android на MacBook без кабелів, Telegram-стиснення і хмар? **PairDrop** працює через WebRTC прямо у вашій локальній Wi-Fi мережі на максимальній швидкості роутера.

Просто відкриваєте локальну адресу на обох пристроях — вони миттєво бачать один одного, і файл летить напряму P2P (навіть не навантажуючи диск сервера!).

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

## 5. Memos — блискавичний приватний мікроблог для швидких думок (~35 МБ RAM)

Obsidian — чудовий інструмент для великої бази знань, але інколи хочеться за 2 секунди закинути коротку думку, команду Linux, фото чека чи посилання в хронологічну стрічку — як приватний Twitter/X тільки для себе.

**Memos** написаний на Go, зберігає все в один акуратний файл SQLite, підтримує Markdown, хештеги, діаграми та має відкритий API (можна навіть відправляти туди нотатки через Telegram-бота або Apple Shortcuts).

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

## 6. Speedtest Tracker — чесний моніторинг вашого провайдера 24/7 (~120 МБ RAM)

Провайдер обіцяє гігабіт, але ввечері у п'ятницю YouTube раптом починає гальмувати? **Speedtest Tracker** автоматично запускає тести швидкості за розкладом (наприклад, раз на годину або кожні 4 години), малює красиві графіки Download / Upload / Ping / Jitter і може присилати алерти, якщо швидкість впала нижче заданого порогу.

Наступного разу, коли звертатиметеся в техпідтримку, у вас на руках буде історія вимірювань за весь місяць!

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
      - APP_KEY=base64:Згенеруйте_через_openssl_rand_base64_32
      - DB_CONNECTION=sqlite
      - SPEEDTEST_SCHEDULE=0 */4 * * *
    volumes:
      - ./speedtest:/config
    ports:
      - "8087:80"
```

*(Порада: не ставте занадто частий інтервал на кшталт кожні 15 хвилин — раз на 3–4 години ідеально показує картину й не забиває ваш канал зайвим трафіком).*

---

## 7. Actual Budget — потужні особисті фінанси замість YNAB (~60 МБ RAM)

Платний **YNAB (You Need A Budget)** коштує понад $109 на рік. **Actual Budget** — це неймовірно відполірований open-source аналог із методологією конвертів (*envelope budgeting*), мультивалютністю, графіками чистого капіталу, наскрізним шифруванням та миттєвою синхронізацією між комп'ютером і смартфоном.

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
> **Важливий нюанс для Actual Budget:** через використання `SharedArrayBuffer` у браузері додаток вимагає захищеного з'єднання **HTTPS** (якщо відкривати його не з `localhost`, а з іншого пристрою в мережі). Найкраще одразу вивести його за вашим зворотним проксі — детально ми розбирали це в гайдах про [локальні домени через AdGuard + Nginx Proxy Manager](/posts/local-domains-adguard-nginx-proxy/) та [безкоштовні SSL-сертифікати Let's Encrypt через DNS Challenge](/posts/secure-local-domains-letsencrypt-dns-challenge/).

---

## Що цей стек замінює на практиці?

Погляньте, скільки платних підписок і «брудних» онлайн-сайтів із рекламою ви прибираєте за один спокійний п'ятничний вечір:

![Порівняння хмарних підписок і self-hosted Docker альтернатив](/assets/img/posts/selfhosted-cloud-alternatives-comparison.jpg)
_Мал. 2. Хмарні сервіси проти вашого домашнього Docker-стеку: економія бюджету і 100% контроль над даними_

---

## Підсумки

Усі 7 сервісів разом:
* Споживають **менше 750 МБ оперативної пам'яті** — вони легко помістяться навіть на скромному VPS за 4 € або поруч з основним стеком у вашій [Docker VM на Proxmox](/posts/proxmox-lxc-vs-vm-docker-quicksync-guide/).
* Розгортаються копіпастом у `docker compose up -d` буквально за чашкою кави.
* Дають відчутну користь не «колись у теорії», а вже на цих вихідних — від перекидання фоток через PairDrop і об'єднання PDF до розумного збереження закладок у Karakeep.

Гарної п'ятниці та затишних вихідних без жодного аварійного ребуту продакшену! ☕🐳
