---
title: "Paperless-ngx + OCR українською у Docker: перетворюємо хаос із чеків, гарантійок та PDF на розумний домашній архів"
date: 2026-12-17 18:15:00 +0200
categories: [homelab, docker]
tags: [paperless-ngx, docker, ocr, self-hosted, homelab, productivity, docker-compose, postgres, backup, ollama]
image:
  path: /assets/img/posts/paperless-ngx-docker-ocr-cover.jpg
  alt: Paperless-ngx у Docker із OCR — перетворення паперових чеків і PDF на розумний цифровий архів із миттєвим пошуком
alt_lang_url: /posts/paperless-ngx-docker-ocr-smart-archive-guide-en/
---

[🇬🇧 Read this article in English](/posts/paperless-ngx-docker-ocr-smart-archive-guide-en/)

---

Поруч з [Immich](/posts/immich-selfhosted-google-photos-homelab/) (для фото) та [Vaultwarden](/posts/vaultwarden-bitwarden-docker-ssl-backups/) (для паролів) у світі self-hosting існує третій абсолютний «killer app», після встановлення якого неможливо уявити, як ти жив без нього раніше. Це — **Paperless-ngx**.

Згадайте той момент, коли зламався SSD чи пилосос на гарантії, а ви 40 хвилин перевертаєте шухляду з вицвілими термочеками, шукаючи гарантійний талон. Або коли терміново потрібен скан ІПН, квитанція за комуналку трирічної давності чи договір оренди.

**Paperless-ngx** повністю знищує паперовий хаос: ви просто фотографуєте чек зі смартфона (або кидаєте PDF у папку / на пошту), а сервер сам розпізнає весь текст через **Tesseract OCR** (включно з **українською + англійською**), автоматично ставить теги, дату й назву магазину, і перетворює звичайну картинку на **пошуковий PDF/A**. Знайти будь-який чек за серійним номером чи назвою товару тепер займає **0.2 секунди**!

![Пайплайн Paperless-ngx: від паперового хаосу до миттєвого повнотекстового пошуку](/assets/img/posts/paperless-ngx-ocr-pipeline-diagram.jpg)
_Мал. 1. Як працює Paperless-ngx: автоматичний прийом документів, розпізнавання тексту OCR, розумне тегування та миттєвий пошук_

---

## 1. Архітектура стеку Paperless-ngx у Docker

Під капотом Paperless-ngx — це зріла, швидка й модульна система, яка ідеально лягає в [Dockge на вашому Homelab міні-ПК](/posts/homelab-migration-truenas-to-proxmox-dockge-part-1/) або на VPS із 2+ ГБ RAM:

![Архітектура Docker Compose для Paperless-ngx](/assets/img/posts/paperless-ngx-docker-stack-architecture.jpg)
_Мал. 2. Контейнерна архітектура Paperless-ngx: вебсервер + OCR-воркер, PostgreSQL 16, Redis 7 та опціональні Tika/Gotenberg для офісних файлів_

* **`paperless-ngx`** — веб-інтерфейс (`:8000`) та фоновий воркер розпізнавання тексту OCR.
* **`PostgreSQL 16`** — надійна база метаданих і швидкий повнотекстовий пошуковий індекс.
* **`Redis 7`** — брокер черги задач (щоб ви могли закинути одразу 50 сканів, і інтерфейс не гальмував).
* **`Gotenberg + Apache Tika` (опціонально)** — якщо хочете кидати в архів не тільки PDF і фото, а й `.docx`, `.xlsx`, `.odt` чи `.eml` (вони автоматично конвертуються в архівний PDF).

---

## 2. Готовий `docker-compose.yml` із українським та англійським OCR

Створіть директорію `/opt/stacks/paperless` (або новий стек у Dockge) і збережіть готовий бойовий `compose.yaml`. Зверніть увагу на блок **`PAPERLESS_OCR_LANGUAGES`** та **`PAPERLESS_OCR_LANGUAGE`** — саме тут більшість новачків робить помилку!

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
      POSTGRES_PASSWORD: Змініть_На_Надійний_Пароль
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
      # Біндимо локально (або приберіть ports: за Nginx Proxy Manager!)
      - "127.0.0.1:8000:8000"
    volumes:
      - ./data:/usr/src/paperless/data
      - ./media:/usr/src/paperless/media
      - ./export:/usr/src/paperless/export
      - ./consume:/usr/src/paperless/consume
    environment:
      # --- База даних та брокер ---
      PAPERLESS_REDIS: redis://broker:6379
      PAPERLESS_DBHOST: db
      PAPERLESS_DBNAME: paperless
      PAPERLESS_DBUSER: paperless
      PAPERLESS_DBPASS: Змініть_На_Надійний_Пароль

      # --- Доступ та безпека ---
      # Обов'язково вкажіть ваш домен, інакше при вході через HTTPS буде помилка CSRF!
      PAPERLESS_URL: https://docs.home.example.com
      PAPERLESS_SECRET_KEY: Згенеруйте_через_openssl_rand_base64_48
      PAPERLESS_TIME_ZONE: Europe/Kyiv
      PAPERLESS_ADMIN_USER: admin
      PAPERLESS_ADMIN_PASSWORD: Тимчасовий_Пароль_Адміна

      # --- Магія OCR: українська + англійська ---
      # Завантажує мовний пакет Tesseract при старті (eng вже вбудовано)
      PAPERLESS_OCR_LANGUAGES: ukr
      # Комбіноване розпізнавання двомовних чеків, контрактів та інвойсів
      PAPERLESS_OCR_LANGUAGE: ukr+eng
      # Не переробляти OCR, якщо PDF вже містить текстовий шар (економить CPU!)
      PAPERLESS_OCR_MODE: skip
```

> [!IMPORTANT]
> **Часта помилка новачків із `PAPERLESS_URL`:** Якщо ви відкриваєте Paperless-ngx за [Nginx Proxy Manager](/posts/local-domains-adguard-nginx-proxy/) по `https://docs.home.example.com`, але забули прописати цю адресу в змінній `PAPERLESS_URL`, Django заблокує логін із помилкою **`CSRF verification failed`**. Пропишіть домен одразу!

Запускаємо стек:
```bash
docker compose up -d
```
При першому запуску контейнер завантажить мовний пакет `tesseract-ocr-ukr` (займе ~30 секунд), автоматично прожене міграції БД і створить користувача `admin`. Далі просто відкривайте веб-інтерфейс!

---

## 3. Як закидати документи за 3 секунди (забудьте про ручне завантаження)

Головний секрет того, чому Paperless-ngx реально приживається у побуті — **максимально лінивий ввід документів**:

### 1. Смартфон — сканування чеків прямо біля каси
Поставте безкоштовний open-source додаток **Paperless Mobile** (Android / iOS) або **QuickScan** (iOS).
* Наводите камеру на чек чи гарантійку → додаток сам вирівнює перспективу, підтягує контраст і одним кліком відправляє файл прямо у ваш Paperless-ngx (через локальний Wi-Fi або [NetBird / Tailscale](/posts/netbird-vs-tailscale-headscale-self-hosted-vpn-guide/)!).
* Термочек, який за пів року вицвіте до білого паперу, назавжди збережений із пошуком по кожному рядку.

### 2. Автоматичний збір квитанцій із пошти (Email / IMAP)
У налаштуваннях Paperless-ngx (`Mail → Mail Accounts & Rules`) можна підключити поштову скриньку (наприклад, Gmail через App Password) і створити правило:
* Кожні 10 хвилин заглядати в папку/ярлик **`Receipts`**;
* Забирати всі PDF-вкладення (рахунки за світло, інтернет, квитки на потяг, інвойси від хостера);
* Автоматично вішати тег `Фінанси` і позначати лист прочитаним!

### 3. Папка `consume/` (Dropzone)
Будь-який файл, який ви просто перетягнете в розшарену папку `./consume` (наприклад, через SMB/NFS із комп'ютера або мережевого сканера), за 5 секунд автоматично зникне звідти й опиниться в архіві вже з розпізнаним текстом!

---

## 4. Авто-тегування: вбудований ML + тренд 2026 (`Paperless-AI` + Ollama)

У Paperless-ngx уже вбудований легкий класифікатор машинного навчання (`Auto`): щойно ви вручну розставите теги й кореспондентів (*«Нова Пошта»*, *«Rozetka»*, *«Комуналка»*, *«Медицина»*) першим 15–20 документам, система почне **сама вгадувати**, куди покласти кожен новий чек!

А якщо хочеться справжньої магії 2026 року — поруч із Paperless-ngx у тому ж Docker-стеку можна підняти проєкт **Paperless-AI** (`clusterzx/paperless-ai`), підключивши його до вашої [локальної Ollama](/posts/local-ai-ollama-open-webui-docker/) (наприклад, `llama3.2` або `qwen2.5`). Тоді локальна нейромережа без жодного витоку даних у хмару буде сама читати кожен новий договір і генерувати для нього ідеальну зрозумілу назву, теги та короткий опис!

---

## 5. Найголовніше — як бекапити архів, щоб не втратити документи

Особисті документи — це не фільми, які можна перекачати. У Paperless-ngx є фантастична вбудована утиліта **`document_exporter`**, яка робить чистий, самодостатній бекап (усі оригінали + архівні PDF + `manifest.json` із тегами), який можна відновити на будь-якому новому сервері за 2 хвилини:

```bash
docker compose exec -T webserver document_exporter ../export --delete --zip
```

Додайте цю одну команду в нічний `cron` (або системний таймер), а папку `./export` автоматично забирайте на ваш TrueNAS чи шифрований [бекап Restic + Rclone](/posts/restic-rclone-backups/)!

---

## Підсумки

**Paperless-ngx** — це той самий рідкісний self-hosted інструмент, який уже за перший місяць окупає весь ваш Homelab спокоєм і зекономленим часом:
* Розпізнає українські й англійські документи (`ukr+eng`) із коробки.
* Споживає ~300–450 МБ RAM у простої та не потребує жодної хмарної підписки.
* Перетворює купу папірців на захищений, структурований цифровий сейф із пошуком за долі секунди.

Якщо у вас на міні-ПК чи VPS є вільних 5 хвилин сьогодні ввечері — обов'язково підніміть Paperless-ngx і відскануйте свої перші 5 гарантійок. За кілька місяців ви собі за це щиро подякуєте! 📄🔍
