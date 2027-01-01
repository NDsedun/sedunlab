---
title: "Повний CLI та Terminal Stack 2027: Atuin, Yazi, Mise, Ripgrep і TUI-кокпіт на базі Rust"
date: 2027-01-01 11:20:00 +0200
categories: [linux, tools]
tags: [cli, terminal, rust, atuin, yazi, mise, ripgrep, fzf, lazygit, lazydocker, devops, productivity]
image:
  path: /assets/img/posts/terminal-cli-stack-2027-cover.jpg
  alt: Сучасний CLI та термінальний стек 2027 року на базі Rust та Go
alt_lang_url: /posts/ultimate-cli-terminal-stack-2027-guide-en/
---

[🇬🇧 Read this article in English](/posts/ultimate-cli-terminal-stack-2027-guide-en/)

---

Якщо ви вже оновили сам термінал до [Ghostty + Zellij](/posts/ghostty-zellij-vs-tmux-modern-terminal-guide/), налаштували гарний промпт через [Oh My Posh](/posts/terminal-styling-oh-my-posh-guide/) і замінили старі `ls`/`cat`/`top` на [eza, bat і btop](/posts/modern-cli-tools-linux-upgrade/) — вітаю, ви пройшли перший рівень.

Але у 2027 році командний рядок зробив ще один потужний стрибок уперед. Сьогодні термінал — це вже не просто чорне вікно для вводу команд, а цілісна модульна робоча станція, написана переважно на **Rust і Go**: із зашифрованою синхронізацією історії між усіма серверами, асинхронним файловим менеджером із прев'ю зображень і PDF, єдиним менеджером усіх мов програмування та інтерактивними TUI-панелями для Git і Docker.

У цьому гайді збираємо **повний 6-шаровий CLI/Terminal Stack 2027**, розбираємо найпотужніші інструменти нового покоління (**Atuin**, **Yazi**, **Mise**, **Ripgrep + fd + fzf**, **Lazygit + Delta**, **Lazydocker**) і даємо готовий набір команд, який можна розгорнути на Linux, macOS або Windows за 5 хвилин.

---

## 1. Архітектура сучасного термінала: 6 шарів стеку 2027

Замість того щоб хаотично встановлювати десятки випадкових утиліт, сучасний термінал найкраще будувати пошарово — кожен інструмент закриває одну чітку задачу й не заважає іншим:

![Архітектура 6-шарового CLI та термінального стеку 2027 року](/assets/img/posts/terminal-stack-2027-architecture-map.jpg)
_Мал. 1. Шість шарів сучасного CLI-стеку 2027: від GPU-емулятора та промпту до AI-ready історії команд і TUI-кокпіту_

1. **Емулятор і мультиплексор:** [Ghostty + Zellij](/posts/ghostty-zellij-vs-tmux-modern-terminal-guide/) (або Windows Terminal) — GPU-рендеринг і зручне розбиття екрана без вивчення десятків хоткеїв `tmux`.
2. **Промпт і базові утиліти:** [Oh My Posh](/posts/terminal-styling-oh-my-posh-guide/) (або Starship) + [eza, bat, btop, zoxide](/posts/modern-cli-tools-linux-upgrade/) — миттєвий контекст Git і сучасна заміна `ls`/`cat`/`cd`.
3. **Розумна історія команд:** **Atuin** — SQLite-база, миттєвий нечіткий пошук, E2E-синхронізація та контекст для AI-агентів.
4. **Файли та блискавичний пошук:** **Yazi** + **`rg` (ripgrep)** + **`fd`** + **`fzf`** — навігація без дотику до миші.
5. **Рантайми, змінні та задачі:** **Mise (`mise-en-place`)** — один бінарник замість `nvm`, `pyenv`, `asdf`, `direnv` та `Makefile`.
6. **TUI-кокпіт для Git і Docker:** **Lazygit + Delta** та **Lazydocker** — візуальний контроль без запуску важких Electron-додатків.

---

## 2. Шпаргалка міграції: старий Unix проти стеку 2027

Збережіть цю таблицю — вона показує, що саме варто замінити в щоденній роботі:

![Порівняння класичних утиліт Unix та сучасних CLI-інструментів 2027 року](/assets/img/posts/legacy-unix-vs-modern-cli-2027.jpg)
_Мал. 2. Шпаргалка переходу з класичних утиліт 1970–2000-х на сучасний Rust/Go стек 2027 року_

---

## 3. `Atuin` — «магічна» історія команд у SQLite + E2E Sync + AI Threads

Класичний файл `~/.bash_history` або `~/.zsh_history` безнадійно застарів: він губить команди при роботі в кількох вкладках, не знає, у якій папці ви запускали скрипт і чи завершився він помилкою, а пошук по `Ctrl+R` перетворюється на біль.

**Atuin** замінює текстовий файл історії на швидку базу **SQLite**, зберігаючи повний контекст кожної команди: час виконання, тривалість, код виходу (`exit code`), робочу директорію та хост.

### Чому Atuin у 2027 — це must-have:
* **Наскрізна E2E-синхронізація (або свій self-hosted сервер):** запустили складний `docker compose` чи `rsync` на робочому ноутбуці — через секунду знайшли його по `Ctrl+R` на домашньому ПК або VPS.
* **Фільтрація за контекстом:** у вікні `Ctrl+R` можна перемикати область пошуку між «тільки ця папка», «тільки цей хост» або «усі мої машини».
* **Новинки 2026–2027 — Atuin Threads і MCP-сервер:** Atuin тепер уміє індексувати сесії консольних AI-агентів (Claude Code, Codex, OpenCode) через `atuin resume`, а вбудований **MCP-сервер** дозволяє агенту безпечно перевірити, які команди ви щойно запускали й на якій помилці зупинилися.

```bash
# Підключення Atuin у ~/.zshrc (або bash / fish / PowerShell)
eval "$(atuin init zsh)"
```

---

## 4. `Yazi` — блискавичний асинхронний файловий менеджер на Rust

Якщо ви досі тримаєте `mc` (Midnight Commander) або `ranger` для швидкого розбору папок на сервері, спробуйте **Yazi**. Він написаний на Rust із повністю асинхронним вводом-виводом: інтерфейс ніколи не «підвисає», навіть коли ви відкриваєте директорію на 50 000 файлів або великий архів.

### Головні фішки Yazi:
* **Вбудовані прев'ю прямо в терміналі:** показує зображення (через протоколи Kitty, Sixel, iTerm2 — ідеально в парі з Ghostty), сторінки PDF, вміст архівів, відеокадри та код із підсвіткою синтаксису.
* **Пакетний менеджер `ya pkg`:** теми оформлення та Lua-плагіни (статус Git у дереві файлів, розумні рамки, інтеграція з `zoxide`) ставляться однією командою `ya pkg add`.
* **Масове перейменування й мультиселект:** виділяєте файли пробілом, натискаєте `r` — відкривається ваш редактор (`nvim`/`nano`), де можна перейменувати десятки файлів як звичайний текст.

**Золота порада — додайте функцію `y` у свій профіль оболонки.** Тоді при виході з Yazi кнопкою `q` ваш термінал автоматично перейде в ту теку, на якій ви зупинилися:

```bash
function y() {
  local tmp="$(mktemp -t "yazi-cwd.XXXXXX")" cwd
  yazi "$@" --cwd-file="$tmp"
  if cwd="$(command cat -- "$tmp")" && [ -n "$cwd" ] && [ "$cwd" != "$PWD" ]; then
    builtin cd -- "$cwd"
  fi
  rm -f -- "$tmp"
}
```

---

## 5. `Mise` (`mise-en-place`) — один інструмент замість `nvm`, `pyenv`, `asdf` і `Makefile`

У більшості розробників і DevOps-інженерів на машині живе цілий зоопарк менеджерів версій: `nvm` для Node.js (який відчутно гальмує запуск кожного нового вікна термінала), `pyenv` для Python, `gvm` для Go, `tfenv` для Terraform, а ще `direnv` для `.env`-змінних.

**Mise** (написаний на Rust) замінює **усе це одним бінарником** без затримки при старті оболонки. Достатньо покласти у корінь проєкту файл `mise.toml`:

```toml
[tools]
node = "22"
python = "3.13"
terraform = "1.10"

[env]
APP_ENV = "development"
_.file = ".env"

[tasks.lint]
description = "Run code checks"
run = "ruff check . && npm run lint"
```

Щойно ви заходите в папку проєкту, Mise миттєво підставляє потрібні версії рантаймів і змінні середовища. А серед свіжих можливостей 2026–2027 років — запуск задач тільки для змінених файлів (`mise run --affected`), історія виконань (`mise tasks history`) та режим посиленої безпеки `paranoid = true`, який вимагає вашого явного підтвердження перед виконанням конфігів із чужих репозиторіїв.

---

## 6. Реактивна трійця пошуку: `ripgrep` (`rg`) + `fd` + `fzf`

Якщо у вас досі трапляється рефлекс писати `grep -rn "pattern" .` або `find . -name "*.yml"`, перехід на цю трійцю поверне вам десятки хвилин щодня:

* **`ripgrep` (`rg`):** шукає текст по коду в 10–50 разів швидше за GNU `grep`, автоматично ігнорує `.git`, `node_modules` та все, що прописано в `.gitignore`.
* **`fd`:** людська заміна `find`. Замість `find . -type f -iname "*docker*"` ви просто пишете `fd docker`.
* **`fzf`:** універсальний інтерактивний фільтр для будь-якого списку в терміналі.

Найкраще вони працюють разом. Спробуйте цей однорядковий аліас для миттєвого пошуку файлів із кольоровим прев'ю через `bat`:

```bash
alias pf="fd --type f --hidden --exclude .git | fzf --preview 'bat --color=always --style=numbers --line-range=:200 {}'"
```

Набираєте `pf`, починаєте вводити частину назви файлу — праворуч одразу бачите підсвічений вміст файлу, натискаєте `Enter` і отримуєте точний шлях.

---

## 7. TUI-кокпіт без важких GUI: `Lazygit` + `Delta` та `Lazydocker`

Іноді потрібно побачити повну картину по Git-гілках або контейнерах Docker, але відкривати важкий GUI-клієнт або лізти у вебпанель — зайва трата часу (особливо коли ви підключені до VPS по [захищеному FIDO2 SSH](/posts/fido2-ssh-passkeys-hardware-security-keys/) або [постквантовому SSH](/posts/post-quantum-ssh-ml-kem-guide/)).

### `Lazygit` + `Delta`
* **Lazygit** відкриває в терміналі повний інтерактивний інтерфейс для Git: додати в коміт окремі рядки файлу (натисканням `Space`), зробити інтерактивний `rebase` або `squash`, переглянути історію комітів та вирішити конфлікти злиття можна за секунди без зазубрювання прапорців.
* **Delta** робить будь-який `git diff` схожим на перегляд змін у GitHub: із підсвіткою синтаксису, нумерацією рядків і режимом `side-by-side`.

Додайте в `~/.gitconfig`, щоб увімкнути `delta` глобально:

```ini
[core]
    pager = delta

[interactive]
    diffFilter = delta --color-only

[delta]
    navigate = true
    side-by-side = true
    line-numbers = true
```

### `Lazydocker`
Якщо ви керуєте домашнім сервером із [Ultimate Homelab Stack 2027](/posts/ultimate-homelab-stack-2027-top-10-self-hosted-docker-apps/) або VPS із [Beszel](/posts/beszel-lightweight-docker-monitoring-vps/), **`lazydocker`** стане улюбленою командою в SSH-сесії. Один запуск — і на одному екрані бачите всі контейнери, живе споживання CPU/RAM, логи в реальному часі, рестарт кнопкою `r` і швидкий вхід у shell контейнера кнопкою `E`.

---

## 8. Швидкий старт: ставимо весь стек за 5 хвилин

### macOS та Linux (через Homebrew)
```bash
brew install atuin yazi mise ripgrep fd fzf lazygit git-delta lazydocker eza bat zoxide
```

### Windows 11 (через `winget`)
```powershell
winget install Atuinsh.Atuin sxyazi.yazi jdx.mise BurntSushi.ripgrep.MSVC sharkdp.fd junegunn.fzf JesseDuffield.lazygit dandavison.delta JesseDuffield.lazydocker
```

### Мінімальний «золотий» блок ініціалізації (`~/.zshrc` або `~/.bashrc`)
```bash
# 1. Розумна історія команд (Atuin)
eval "$(atuin init zsh)"

# 2. Менеджер версій та середовищ (Mise)
eval "$(mise activate zsh)"

# 3. Розумний перехід по папках (Zoxide)
eval "$(zoxide init zsh)"

# 4. Базові сучасні аліаси
alias ls="eza --icons"
alias ll="eza -la --icons --git"
alias cat="bat --paging=never"
alias lg="lazygit"
alias lzd="lazydocker"
```

*(Для `bash` просто замініть `zsh` на `bash` у трьох рядках `eval`, а для PowerShell 7 використайте `Invoke-Expression (& mise activate pwsh | Out-String)` та `atuin init powershell | Out-String | Invoke-Expression`.)*

---

## Підсумок: із чого почати сьогодні?

Не обов'язково мігрувати все за один вечір. Якщо хочете відчути найбільший «вау-ефект» уже в перші 10 хвилин, почніть із трійки **Atuin + Yazi + Mise**, а далі додайте **Lazygit** і **`rg`/`fzf`**. У зв'язці з [Ghostty + Zellij](/posts/ghostty-zellij-vs-tmux-modern-terminal-guide/) та [Oh My Posh](/posts/terminal-styling-oh-my-posh-guide/) цей стек перетворює звичайний термінал на надшвидке, портативне й приємне в роботі середовище, яке однаково добре почувається і на локальному ноутбуці, і на віддаленому Linux VPS.
