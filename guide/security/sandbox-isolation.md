---
title: "Sandbox Isolation for Coding Agents"
description: "Running Claude Code safely in isolated environments with Docker, native sandbox, and cloud solutions"
tags: [security, sandbox, devops, guide]
---

> 🇷🇺 Неофициальный перевод на русский. Оригинал: [guide/security/sandbox-isolation.md](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/security/sandbox-isolation.md) — Florian Bruniaux, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.ru). Перевод машинный (Qwen) с выборочной вычиткой; при расхождении верен оригинал.


# Изоляция песочницы для кодинг-агентов

> **Уверенность**: Tier 2 (официальная документация Docker + проверенная документация вендоров)
> **Время чтения**: ~10 минут
> **Область**: Безопасный запуск Claude Code в изолированных средах
> **Дополнительное чтение**: [почему именно изоляция, а не разрешения, — настоящая граница безопасности](https://www.florian.bruniaux.com/guides/claude-code-attack-surface/) подробнее разбирает именно этот компромисс.

---

<a id="tldr"></a>

## Коротко

| Решение | Изоляция | Локально/облако | Лучше всего для |
|----------|-----------|-------------|----------|
| **Docker Sandboxes** | microVM (гипервизор) | Локально | Максимальная безопасность, нужен Docker-in-Docker |
| **Родная песочница CC** | Процесс (Seatbelt/bubblewrap) | Локально | Лёгкая повседневная разработка, доверенный код |
| **Fly.io Sprites** | Firecracker microVM | Облако | Агентные рабочие процессы через API |
| **E2B** | Firecracker microVM | Облако | Мультифреймворковые ИИ-приложения |
| **Vercel Sandboxes** | Firecracker microVM | Облако | Экосистема Next.js / Vercel |
| **Cloudflare Sandbox SDK** | Контейнер | Облако | Serverless на базе Workers |
| **agentOS** (Rivet) | V8 isolate + WASM-песочница, без гипервизора | В процессе, без облачного аккаунта | Агенты внутри Node, без зависимости от провайдера |
| **just-bash** (Vercel) | Отсутствует (симуляция оболочки, без ВМ) | В процессе, без облачного аккаунта | Встраиваемый инструмент bash, разработка/тесты, демо-терминалы |

Быстрый старт:

```bash
docker sandbox run claude ~/my-project
```

---

## 1. Проблема: безопасная автономность

Система разрешений Claude Code защищает вас от непреднамеренных действий. Но она порождает напряжение:

- **`--dangerously-skip-permissions`** снимает все ограничители: Claude может выполнить `rm -rf`, `git push --force` или `DROP TABLE` без спроса. На голом хосте это опасно.
- **Усталость от разрешений**: подтверждение каждого изменения файла и каждой shell-команды замедляет автономные рабочие процессы. Для крупных рефакторингов или CI-конвейеров интерактивное подтверждение непрактично.
- **Разрыв**: как запускать Claude Code автономно и при этом безопасно?

**Ответ**: изолируйте среду выполнения. Пусть агент работает свободно внутри песочницы, где радиус поражения ограничен. Песочница и есть граница безопасности, а не система разрешений.

---

## 2. Подходы к изоляции

```mermaid
flowchart TD
    A[Need autonomous Claude Code] --> B{Where?}
    B -->|Local development| C{Docker Desktop available?}
    B -->|CI/CD pipeline| D[Cloud sandbox]
    B -->|Serverless / API| E[Cloudflare Sandbox SDK]
    B -->|Minimal setup| F[Native CC sandbox mode]

    C -->|Yes| G[Docker Sandboxes<br/>microVM isolation]
    C -->|No| F

    D --> H{Preference?}
    H -->|Persistent VMs| I[Fly.io Sprites]
    H -->|Open-source| J[E2B]
    H -->|Vercel ecosystem| K[Vercel Sandboxes]
```

---

## 3. Docker Sandboxes

> **Источник**: [docs.docker.com/ai/sandboxes/](https://docs.docker.com/ai/sandboxes/)
> **Требуется**: Docker Desktop 4.58+ (macOS или Windows)

Docker Sandboxes запускают ИИ-агентов для кодинга в изоляции на базе microVM прямо на вашей машине. Каждая песочница получает собственный закрытый Docker-демон и файловую систему. Песочницы не отображаются в `docker ps`, поскольку это ВМ, а не контейнеры.

### Быстрый старт

```bash
# Create and run a sandbox with your project
docker sandbox run claude ~/my-project

# Run with autonomous mode (safe inside sandbox)
docker sandbox run claude ~/my-project -- --dangerously-skip-permissions

# Pass a prompt directly
docker sandbox run claude ~/my-project -- "Refactor auth module to use JWT"

# Continue a previous session
docker sandbox run my-sandbox -- --continue
```

### Архитектура

```
┌──────────────────────────────────────────────────────────┐
│                     HOST MACHINE                          │
│                                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │              DOCKER SANDBOX (microVM)               │  │
│  │                                                    │  │
│  │  ┌──────────────┐  ┌───────────────────────────┐  │  │
│  │  │ Claude Code   │  │ Private Docker daemon     │  │  │
│  │  │ (--dsp mode)  │  │ (isolated from host)      │  │  │
│  │  └──────────────┘  └───────────────────────────┘  │  │
│  │                                                    │  │
│  │  ┌──────────────────────────────────────────────┐  │  │
│  │  │ Workspace: ~/my-project (synced with host)   │  │  │
│  │  │ Same absolute path as host                   │  │  │
│  │  └──────────────────────────────────────────────┘  │  │
│  │                                                    │  │
│  │  Base: Ubuntu, Node.js, Python 3, Go, Git,        │  │
│  │        Docker CLI, GitHub CLI, ripgrep, jq         │  │
│  │  User: non-root 'agent' with sudo                 │  │
│  └────────────────────────────────────────────────────┘  │
│                                                          │
│  Host Docker daemon: NOT accessible from sandbox          │
│  Host filesystem: NOT accessible (except workspace)       │
└──────────────────────────────────────────────────────────┘
```

Ключевые свойства:
- **Синхронизация рабочей области**: каталог хоста монтируется по тому же абсолютному пути внутри песочницы
- **Полная изоляция**: агент не имеет доступа к Docker-демонам хоста, к контейнерам хоста и к файлам вне рабочей области
- **Закрытый Docker**: у каждой песочницы свой Docker-демон для сборки и запуска контейнеров
- **Claude работает с `--dangerously-skip-permissions`**: это намеренно, поскольку границей безопасности служит песочница

### Сетевые политики

Управляйте тем, к чему песочница имеет доступ в сети.

```bash
# View network activity
docker sandbox network log my-sandbox

# Set up denylist mode (block all, allow specific)
docker sandbox network proxy my-sandbox \
  --policy deny \
  --allow-host api.anthropic.com \
  --allow-host "*.npmjs.org" \
  --allow-host "*.pypi.org" \
  --allow-host github.com

# Set up allowlist mode (allow all, block specific)
docker sandbox network proxy my-sandbox \
  --policy allow \
  --block-host "*.malicious-domain.com" \
  --block-cidr "192.168.0.0/16"
```

| Режим | Поведение по умолчанию | Сценарий применения |
|------|-----------------|----------|
| **Allowlist** (по умолчанию) | Разрешает большую часть трафика, блокирует отдельные назначения | Общая разработка |
| **Denylist** | Блокирует весь трафик, разрешает только указанные назначения | Среды с повышенными требованиями к безопасности |

**Блокируемые диапазоны по умолчанию**: частные CIDR (`10.0.0.0/8`, `127.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `169.254.0.0/16`) и их эквиваленты в IPv6.

**Сопоставление по шаблонам**: точное (`example.com`), с указанием порта (`example.com:443`), маски (`*.example.com` совпадает только с поддоменами). Побеждает самый специфичный шаблон.

**Оговорка о безопасности**: фильтрация по доменам не анализирует содержимое трафика. Широкие разрешения (например, `github.com`) открывают доступ к контенту, созданному пользователями. Проверка HTTPS в режиме bypass не выполняется.

**Хранение конфигурации**: для каждой песочницы отдельно в `~/.docker/sandboxes/vm/[name]/proxy-config.json`. Политики сохраняются между перезапусками.

### Пользовательские шаблоны

Для команд, которым нужны воспроизводимые среды с определённым инструментарием:

```dockerfile
FROM docker/sandbox-templates:claude-code

USER root

# Install project-specific dependencies
RUN apt-get update && apt-get install -y \
    postgresql-client \
    redis-tools

# Install global npm packages
RUN npm install -g pnpm turbo

USER agent
```

Сборка и использование:

```bash
# Build the template
docker build -t my-team-sandbox:v1 .

# Create sandbox with custom template
docker sandbox create my-sandbox \
  --template my-team-sandbox:v1 \
  --load-local-template ~/my-project
```

Используйте пользовательские шаблоны, когда: командные среды, определённые версии инструментов, повторяющиеся настройки, сложные конфигурации. Для простых разовых задач берите значения по умолчанию и позвольте агенту установить нужное самому.

### Справочник по командам

| Команда | Описание |
|---------|-------------|
| `docker sandbox run <agent> <path>` | Создать и запустить песочницу |
| `docker sandbox create <name>` | Создать без запуска |
| `docker sandbox ls` | Список всех песочниц |
| `docker sandbox run <name> -- "prompt"` | Передать промпт |
| `docker sandbox run <name> -- --continue` | Продолжить предыдущую сессию |
| `docker sandbox run <name> -- --dsp` | Сокращение от --dangerously-skip-permissions |
| `docker sandbox network proxy <name>` | Настроить сетевые политики |
| `docker sandbox network log <name>` | Просмотр сетевой активности |

### Аутентификация

**Вариант 1: API-ключ (рекомендуется для headless)**

Задайте `ANTHROPIC_API_KEY` в `~/.bashrc` или `~/.zshrc`. Демон песочницы читает эти файлы, а не текущую shell-сессию. После изменений перезапустите демон. Ключ сохраняется при пересоздании песочницы.

**Вариант 2: интерактивный вход (на сессию)**

Запускается автоматически, если учётные данные не найдены. Чтобы вызвать его вручную, используйте `/login` внутри Claude Code. Аутентификация не сохраняется при уничтожении песочницы.

### Поддерживаемые агенты

| Агент | Провайдер | Статус |
|-------|----------|--------|
| Claude Code | Anthropic | Полная поддержка |
| Codex CLI | OpenAI | Поддерживается |
| Gemini CLI | Google | Поддерживается |
| cagent | Docker | Поддерживается |
| Kiro | AWS | Поддерживается |

### Ограничения

- **Только macOS и Windows** для режима microVM. Linux использует устаревшие песочницы на базе контейнеров (Docker Desktop 4.57+).
- **Требуется Docker Desktop**: недоступно с автономным Docker Engine. Сообщественные альтернативы вроде [dclaude](https://github.com/jedi4ever/dclaude) (Patrick Debois) оборачивают Claude Code в стандартные Docker-контейнеры для сред с одним лишь Docker Engine, но используют изоляцию контейнеров (не microVM) и монтируют сокет Docker хоста — это более слабая граница безопасности.
- **MCP Gateway пока не поддерживается** внутри песочниц.
- **Без проброса GPU**: не подходит для задач обучения ML.
- **Синхронизация рабочей области односторонняя**: изменения внутри песочницы попадают на хост, но одновременные правки на хосте могут конфликтовать.

---

## 4. Родная песочница Claude Code

> **Источник**: [code.claude.com/docs/en/sandboxing](https://code.claude.com/docs/en/sandboxing)
> **Требуется**: macOS (встроено) или Linux/WSL2 (bubblewrap + socat)
> **Возможность**: Claude Code v2.1.0+

Claude Code включает встроенную **родную песочницу**, использующую примитивы уровня ОС для изоляции на уровне процесса. Docker не требуется.

### Архитектура

```
┌──────────────────────────────────────────────────────┐
│                    HOST MACHINE                      │
│                                                      │
│  Claude Code (main process)                          │
│       │                                              │
│       ├─ spawn bash command                          │
│       │                                              │
│       ▼                                              │
│  Sandbox wrapper (Seatbelt/bubblewrap)               │
│       │                                              │
│       ├─ Filesystem: read all, write CWD only        │
│       ├─ Network: SOCKS5 proxy, domain filtering     │
│       ├─ Process: isolated environment               │
│       │                                              │
│       ▼                                              │
│  Command executes with restrictions                  │
│       │                                              │
│       └─ Violations blocked at OS level              │
│                                                      │
└──────────────────────────────────────────────────────┘
```

**Ключевые отличия от Docker Sandboxes**:

| Аспект | Native Sandbox | Docker Sandboxes |
|--------|---------------|------------------|
| **Уровень изоляции** | Процесс (Seatbelt/bubblewrap) | microVM (гипервизор) |
| **Ядро** | Общее с хостом | Отдельное ядро у каждой песочницы |
| **Установка** | 0 зависимостей (macOS), 2 пакета (Linux) | Docker Desktop 4.58+ |
| **Накладные расходы** | Минимальные (~1–3% CPU) | Умеренные (~5–10% CPU, +200 МБ ОЗУ) |
| **Docker-in-Docker** | ❌ Не поддерживается | ✅ Собственный демон Docker |
| **Сценарий применения** | Повседневная разработка, доверенный код | Недоверенный код, максимальная изоляция |

### Примитивы ОС

**macOS**: использует Seatbelt (TrustedBSD Mandatory Access Control)
- Встроен, работает сразу из коробки
- Фильтрация системных вызовов на уровне ядра

**Linux/WSL2**: использует bubblewrap (пространства имён Linux + seccomp)
- Требует установки: `sudo apt-get install bubblewrap socat`
- Создаёт изолированное пространство имён для каждой команды

**WSL1**: ❌ Не поддерживается (bubblewrap требует возможностей ядра, которые недоступны)

**Windows (нативная)**: ❌ Не поддерживается, команды выполняются без песочницы (используйте WSL2 либо задайте `failIfUnavailable: true`, чтобы отказать в запуске)

### Быстрый старт

```bash
# Enable sandboxing (interactive menu)
/sandbox

# Linux/WSL2 only: install prerequisites first
sudo apt-get install bubblewrap socat  # Ubuntu/Debian
sudo dnf install bubblewrap socat      # Fedora
```

**Два режима**:

1. **Режим автоматического разрешения**: команды Bash автоматически одобряются, если выполнены в песочнице (рекомендуется для повседневной разработки; требуется `autoAllowBashIfSandboxed: true`, так как теперь значение по умолчанию — `false`)
2. **Режим обычных разрешений**: все команды требуют одобрения (для высокой степени защиты)

### Пример конфигурации

```json
{
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "autoAllowBashIfSandboxed": true,
    "network": {
      "allowedDomains": [
        "api.anthropic.com",
        "registry.npmjs.org",
        "github.com"
      ]
    },
    "credentials": {
      "files": [
        { "path": "~/.ssh", "mode": "deny" },
        { "path": "~/.aws", "mode": "deny" }
      ]
    }
  }
}
```

Ключа `network.policy` не существует; добавьте `"strictAllowlist": true` в раздел `network`, чтобы отказывать всем хостам вне списка без запроса. `sandbox.credentials` — это механизм, которым песочница описывает сокрытие файлов учётных данных от Bash; см. [Native Sandboxing](./sandbox-native.md#default-behavior), почему одного правила чтения в `permissions.deny` недостаточно.

### Когда использовать native или Docker

**Используйте Native Sandbox, когда**:
- ✅ Повседневная разработка в доверенной команде
- ✅ Лёгкая установка (без Docker Desktop)
- ✅ Приоритет — минимальные накладные расходы
- ✅ Код в основном доверенный
- ✅ Docker-in-Docker не нужен

**Используйте Docker Sandboxes, когда**:
- ✅ Запуск недоверенного кода
- ✅ Максимальная изоляция в целях безопасности (защита от эксплойтов ядра)
- ✅ Нужен собственный демон Docker внутри песочницы
- ✅ Тестирование скриптов, сгенерированных ИИ
- ✅ Продакшн CI/CD с чувствительными рабочими нагрузками

**Дерево решений**:

```
Daily development?
├─ Trusted code + team → Native Sandbox (lightweight)
└─ Untrusted scripts → Docker Sandboxes (max isolation)

Need Docker inside?
├─ Yes → Docker Sandboxes (only option)
└─ No → Either works, prefer Native for simplicity

Maximum security?
├─ Yes (kernel exploit protection) → Docker Sandboxes
└─ Standard (process isolation OK) → Native Sandbox
```

### Ограничения безопасности

**⚠️ Ограничения Native Sandbox** (подробности см. в [guide/security/sandbox-native.md](./sandbox-native.md)):

1. **Общее ядро**: уязвимо к эксплойтам ядра (Docker microVM защищает от этого)
2. **Domain fronting**: возможен обход через CDN (Cloudflare, Akamai)
3. **Unix-сокеты**: при неверной настройке могут предоставить неожиданные привилегии
4. **Файловая система**: слишком широкие права на запись открывают путь к повышению привилегий

**Для недоверенного кода** Docker Sandboxes обеспечивают более сильную изоляцию.

### Открытая среда выполнения

Реализация песочницы доступна в виде npm-пакета с открытым исходным кодом:

```bash
# Use sandbox runtime directly
npx @anthropic-ai/sandbox-runtime <command-to-sandbox>

# Example: sandbox an MCP server
npx @anthropic-ai/sandbox-runtime node mcp-server.js
```

**Репозиторий**: [github.com/anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime)

### Углублённое изучение

Полные технические подробности, примеры конфигурации, устранение неполадок и анализ безопасности —

→ **[Руководство по Native Sandboxing](./sandbox-native.md)**

Охватывает: примитивы ОС, архитектуру сетевого прокси, режимы песочницы, запасной выход, ограничения безопасности, лучшие практики.

---

## 5. Обзор облачных песочниц

### Fly.io Sprites

> **Источник**: [sprites.dev](https://sprites.dev)

Среды выполнения с аппаратной изоляцией, построенные на microVM Firecracker, от Fly.io.

- **Изоляция**: microVM Firecracker с полной аппаратной изоляцией
- **Сохранение состояния**: полностью изменяемая файловая система ext4, автоматический раздел на 100 ГБ
- **Контрольная точка/восстановление**: живые контрольные точки примерно за 300 мс (копирование при записи), восстановление менее чем за секунду
- **Доступ по HTTP**: отдельный URL для каждого Sprite, автоматическая активация по запросу (холодный запуск менее 1 с)
- **Сеть**: политики исходящего трафика уровня 3, переключатели public/private
- **Ресурсы**: до 8 ЦП, 16 ГБ ОЗУ на Sprite
- **API**: CLI (команда `sprite`), REST API, клиентские библиотеки для JavaScript и Go
- **Цены**: оплата по мере использования ($0,07 за ЦП-час, $0,04 за ГБ-час). Пробные кредиты на $30.

### Cloudflare sandbox SDK

> **Источник**: [developers.cloudflare.com/sandbox/](https://developers.cloudflare.com/sandbox/)

Безопасное выполнение кода в изолированных контейнерах, построенное на платформе Cloudflare Workers.

- **Изоляция**: контейнеры (не microVM) на бессерверной среде выполнения Cloudflare
- **Языки**: Python, JavaScript/TypeScript, командная оболочка
- **Сохранение состояния**: монтирование корзины R2 как локальных путей файловой системы
- **API**: TypeScript SDK (`getSandbox()`, `exec()`, `runCode()`, файловые операции, WebSocket)
- **Интеграция**: Claude генерирует код, Sandbox его выполняет, результаты возвращаются в виде текста/визуализаций
- **Цены**: требуется тариф Workers Paid. Основано на ценах платформы Containers.
- **Руководство**: [developers.cloudflare.com/sandbox/tutorials/claude-code/](https://developers.cloudflare.com/sandbox/tutorials/claude-code/)

### Песочницы Vercel

> **Источник**: [vercel.com/docs/vercel-sandbox/](https://vercel.com/docs/vercel-sandbox/)

Эфемерные Linux microVM для ИИ-агентов и генерации кода, общедоступны (GA) с 30.01.2026.

- **Изоляция**: microVM Firecracker, изолированы от переменных окружения, баз данных и облачных ресурсов
- **Производительность**: инициализация менее секунды, автоматическое завершение по окончании задачи
- **Тайм-ауты**: по умолчанию 5 мин, на Hobby — до 45 мин, на Pro/Enterprise — до 5 часов
- **SDK**: классы `Sandbox`, `Command`, `Snapshot`. Снимки файловой системы для более быстрых повторных запусков.
- **Аутентификация**: токены Vercel OIDC (рекомендуется) или токены доступа для внешнего CI/CD
- **Интеграция**: работает с Agent SDK от Claude для автономных задач агентов

### E2B

> **Источник**: [e2b.dev](https://e2b.dev)

Платформа песочниц с открытым исходным кодом для ИИ-агентов и приложений на основе LLM.

- **Изоляция**: microVM Firecracker (та же технология, что и у AWS Lambda)
- **Производительность**: холодная загрузка ~150 мс, возобновление из ожидания менее 25 мс
- **Пользовательские образы**: до 10 ГБ, загрузка менее 2 секунд (Blueprints)
- **Снимки**: сохранение и восстановление полного состояния ВМ
- **Языки**: Python, JavaScript, Ruby, C++, что угодно на Linux. Не зависит от конкретной LLM.
- **Интеграции**: LangChain, LangGraph, LlamaIndex, Vercel/Next.js, Ollama
- **Развёртывание**: облачное размещение, BYOC (AWS/GCP/Azure), самостоятельное размещение в локальном дата-центре/VPC
- **Цены**: бесплатный уровень ($100 кредитов, максимум 1 ч), Pro от $150/мес. (максимум 24 ч)

### Родной режим песочницы Claude Code

> **Источник**: [code.claude.com/docs/en/sandboxing](https://code.claude.com/docs/en/sandboxing)

Встроенная в Claude Code изоляция на уровне процессов (слой 4 в [архитектуре](../core/architecture.md)).

- **Без внешних зависимостей**: работает сразу из коробки
- **Изоляция процессов**: ограничивает набор команд, которые может выполнять Claude
- **Настраивается**: через ключ настроек `sandbox` (см. [Родная песочница](./sandbox-native.md))
- **Ограничения**: это не полноценная изоляция виртуальной машины — общие с хостом ядро и файловая система

Используйте этот вариант, когда Docker недоступен, достаточно лёгкой изоляции или когда песочница нужна как дополнительный слой защиты вместе с другой изоляцией.

### agentOS (Rivet): контрпример внутри процесса

Все перечисленные выше вендоры выставляют счёт через облачный аккаунт. [agentOS](https://agentos-sdk.dev) (`@rivet-dev/agentos`, Apache 2.0, превью-версия `0.0.1`) — нет: после `npm install` внутри вашего собственного процесса Node получает работу Linux-подобная виртуальная машина — без загрузки microVM, без скачивания контейнера, без регистрации у провайдера.

Доверенный sidecar на Rust владеет ядром (многослойная виртуальная файловая система с overlay и монтированиями в S3, Google Drive или каталог хоста; виртуальная таблица процессов с настоящими `fork`/`exec` и сигналами; сокеты, каналы, PTY, DNS). Ни один гостевой системный вызов не попадает на хост напрямую. Недоверенная сторона исполняет гостевой JavaScript на нативном V8 с полным JIT, а 42 скомпилированных пакета, включая настоящие апстримные `git`, `ripgrep`, `sqlite3` и `duckdb`, работают как WASM, собранный против sysroot, которым команда владеет от начала до конца. Это существенно более глубокий подход, чем описанное ниже в §7b песочнирование инструментов MCP на WebAssembly, которое ограничивает один вызов инструмента, а не почти полную пользовательскую среду Linux.

Отличия от обычной песочницы — привязки (bindings): определённая на хосте функция со схемой появляется внутри ВМ как заурядная команда оболочки, так что агент вызывает корпоративный API тем же способом, что и `ls`, а учётные данные вообще не попадают в ВМ.

Прежде чем считать это готовым для продакшена, стоит удержать в голове две вещи. Во-первых, бенчмарки самого вендора (4,8 мс на создание ВМ, от примерно 22 до 131 МБ в зависимости от нагрузки, измерено на единственном i7-12700KF, дата 2026-03-30) не воспроизведены независимо, а формулировка «в 92 раза быстрее облачной microVM» сравнивает запуск изолята V8 с полной загрузкой Linux microVM — две несопоставимые вещи. Во-вторых, «ВМ» — маркетинговый выбор: нигде в стеке нет ни KVM, ни Firecracker, ни аппаратной виртуализации. Модель угроз самого проекта прямо гласит, что граница безопасности — это sidecar и процесс-исполнитель, а не гипервизор; против обычного недоверенного кода агента это надёжно, но против атакующего, ищущего способ вырваться из V8, слабее аппаратной изоляции. Полная оценка: [`docs/resource-evaluations/agentos-in-process-agent-vm.md`](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/docs/resource-evaluations/agentos-in-process-agent-vm.md).

### just-bash (Vercel): симулировать, а не изолировать

[just-bash](https://github.com/vercel-labs/just-bash) (`npm install just-bash`, уже за `3.x`) занимает на внутрипроцессном спектре другой конец по отношению к agentOS. Никакой ВМ здесь нет вовсе, даже безгипервизорной. Это лексер, парсер и интерпретатор bash, написанные прямо на TypeScript и исполняющие команды над виртуальной файловой системой в памяти. Ничего не запускается, ничего не пересекает границу процесса, и вся модель безопасности — обычное сдерживание средствами JavaScript: `DefenseInDepthBox`, которая ограничивает заплатки к `Function`, `eval`, `setTimeout` и `process.*` контекстом `AsyncLocalStorage`; объекты с null-прототипом везде, где скрипт контролирует ключ (переменные окружения, ассоциативные массивы); настраиваемые лимиты ресурсов (`maxCallDepth`, `maxSubstitutionDepth`, `maxExecutionTimeMs` и ещё с дюжину), каждый из которых в собственном `THREAT_MODEL.md` проекта привязан к именованному вектору атаки.

В комплекте идут более 90 команд, эквивалентных coreutils (`grep`, `sed`, `awk`, `find`, `tar`, `jq`), а Python (CPython через Emscripten), JavaScript (QuickJS) и SQLite (sql.js) доступны как явные опции включения — каждая задокументирована как дополнительная площадь безопасности, а не бесплатная функция. Четыре бэкенда файловой системы покрывают практический диапазон: только память, copy-on-write поверх реального каталога, прямое чтение-запись в реальный каталог или таблица монтирований, сочетающая несколько. Класс `Sandbox` намеренно повторяет API `@vercel/sandbox`, так что проект может начать здесь, а позже переключиться на настоящую microVM Vercel Sandbox без переписывания мест вызова.

README говорит об этом без оговорок: «All execution happens without VM isolation» [всё исполнение происходит без изоляции ВМ]. Это настоящий компромисс, а не оговорка, которую можно пробежать глазами. По сравнению с границей agentOS из изолята V8 плюс Rust-sidecar, just-bash даёт меньше сдерживания в обмен на полное отсутствие подвижных частей, кодовую базу, которую можно проаудировать за полдня, и оболочку, работающую одинаково и во вкладке браузера. Он подходит для встроенного инструмента bash у агента, которому вы уже в какой-то мере доверяете, для тестовой/разработческой обвязки (harness) или демонстрации живого терминала — но не для границы против действительно враждебного скрипта. Один пробел, который стоит проверить перед любым коммерческим использованием: в корне репозитория нет файла `LICENSE`, несмотря на заявленный в README Apache-2.0. Полная оценка: [`docs/resource-evaluations/just-bash-simulated-shell.md`](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/docs/resource-evaluations/just-bash-simulated-shell.md).

---

## 6. Матрица сравнения

| Критерий | Docker Sandboxes | Родной CC | Fly.io Sprites | Cloudflare SDK | E2B | Vercel Sandboxes |
|-----------|-----------------|-----------|----------------|----------------|-----|-----------------|
| **Уровень изоляции** | microVM (гипервизор) | Процесс (Seatbelt/bubblewrap) | Firecracker microVM | Контейнер | Firecracker microVM | Firecracker microVM |
| **Изоляция ядра** | ✅ Отдельное ядро | ❌ Общее ядро | ✅ Отдельное ядро | Частично | ✅ Отдельное ядро | ✅ Отдельное ядро |
| **Работает локально** | Да | Да | Нет (облако) | Нет (облако) | Нет (облако) | Нет (облако) |
| **Настройка** | Docker Desktop 4.58+ | 0 зависимостей (macOS), 2 пакета (Linux) | Ключ API | Workers Paid | Ключ API | SDK |
| **Docker-in-Docker** | ✅ Приватный демон | ❌ Не поддерживается | Да | Нет | Да | Да |
| **Контроль сети** | Списки разрешения/запрета | Списки разрешения/запрета (SOCKS5) | L3-политики исходящего трафика | Не детализировано | Не детализировано | Не детализировано |
| **Платформа** | macOS, Windows (WSL2) | macOS, Linux, WSL2 | Любая (API) | Любая (Workers) | Любая (API/SDK) | Любая (SDK) |
| **Накладные расходы** | Умеренные (~5-10% CPU) | Минимальные (~1-3% CPU) | Облако | Облако | Облако | Облако |
| **Бесплатный уровень** | Docker Desktop | Бесплатно | $30 кредитов | Workers Paid | $100 кредитов | Да (с ограничениями) |
| **Лучше всего для** | Максимальная безопасность, нужен Docker | Повседневная разработка, доверенный код | Агенты с управлением через API | Serverless | Мультифреймворкность | Next.js/Vercel |

---

## 7. Рабочие процессы безопасной автономности

### Паттерн: Docker Sandbox + --dangerously-skip-permissions

Рекомендуемый паттерн для локальной автономной разработки:

```bash
# 1. Create a sandbox with your project
docker sandbox create my-feature ~/my-project

# 2. Configure network (optional, recommended for security)
docker sandbox network proxy my-feature \
  --policy deny \
  --allow-host api.anthropic.com \
  --allow-host "*.npmjs.org" \
  --allow-host github.com

# 3. Run Claude autonomously (safe inside sandbox)
docker sandbox run my-feature -- --dangerously-skip-permissions \
  "Refactor the auth module to use JWT. Run all tests before finishing."

# 4. Review changes on host (workspace syncs automatically)
cd ~/my-project && git diff

# 5. If satisfied, commit. If not, discard or re-run.
git add -A && git commit -m "feat: JWT auth (sandbox-generated)"
```

### Паттерн: CI/CD-конвейер с песочницей

Схема для GitHub Actions:

```yaml
jobs:
  agent-task:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run Claude in E2B sandbox
        uses: e2b-dev/e2b-github-action@v1
        with:
          api-key: ${{ secrets.E2B_API_KEY }}
          command: |
            claude --dangerously-skip-permissions \
              -p "Run the full test suite and fix any failures"
```

Для CI/CD облачные песочницы (E2B, Vercel, Sprites) обычно лучше, чем Docker Sandboxes, поскольку не требуют Docker Desktop.

---

<a id="7b-webassembly-based-mcp-tool-sandboxing-experimental"></a>

## 7b. Изоляция инструментов MCP на базе WebAssembly (экспериментально)

> **Confidence**: Tier 3, первичные источники проверены (репозитории GitHub, Microsoft Open Source Blog). По состоянию на июнь 2026 года подтверждённых производственных развёртываний нет.
> **Maturity**: Экспериментально. Ни один из перечисленных здесь инструментов не готов к эксплуатации в production.

Подходы к изоляции из разделов 2–7 ограничивают то, *где* выполняется Claude Code. Отдельная граница изоляции определяет, что могут видеть *инструменты* MCP в ОС, когда Claude Code их вызывает. Без этой границы скомпрометированный или неверно настроенный MCP-сервер работает с теми же привилегиями в ОС, что и ваш процесс Claude Code, — со свободным чтением и записью в файловой системе и исходящим сетевым доступом.

**MCP-сервер, опубликованный по HTTP, требует такого же уровня безопасности, как любой другой API, который вы запускаете в production.** Аутентификация, авторизация и HTTPS для MCP — не факультативные дополнения, а базовый минимум. Локальный MCP-сервер, оставленный без аутентификации или поставленный с незащищёнными настройками по умолчанию, остаётся уязвимой поверхностью атаки, даже если у базовой модели нет ни единого недостатка. Уязвимость живёт в самой открытости сервера, а не в том, что делает LLM.

*Daniel Garnier-Moiroux, Devoxx, 2025 (а также Makan Sepehrifar, 2026)*

WebAssembly предлагает другую модель: каждый инструмент MCP компилируется в компонент `.wasm`, выполняется внутри Wasm-рантайма, а разрешения возможностей объявляются явно. Инструмент получает ровно то, что вы разрешили, и ничего сверх. Модель deny-by-default обеспечивается на уровне рантайма, а не полагается на код самого инструмента.

**Более детерминированная альтернатива — вообще вынести решение о доступе за пределы рассуждений агента.** Вместо того чтобы объявлять разрешения внутри самого инструмента, оберните доступ агента за MCP-сервер, окружённый отдельным детерминированным слоем контроля доступа, с правами, точно ограниченными через OAuth и авторизацию на основе связей (модель OpenFGA). Скомпрометированный или манипулируемый агент не сможет рассуждениями выбить себе более широкие разрешения, если изначально не имел полномочий выдать их себе сам.

*Christoph Bühler, Devoxx, 2026 (а также Deepu Sasidharan, 2025)*

### Доступные инструменты

| Инструмент | Роль | Зрелость |
|------|------|----------|
| [Wassette](https://github.com/microsoft/wassette) (Microsoft) | Рантайм, выполняющий MCP-серверы как Wasm-компоненты; разрешения возможностей объявляются в YAML (пути файловой системы, сетевые хосты, переменные окружения) | v0.4.0, не готов к production (по собственному заявлению) |
| [wasmcp](https://github.com/wasmcp/wasmcp) | Компилирует MCP-серверы в Wasm-компоненты с изоляцией на границе WIT | Ранняя стадия, документация по обеспечению ограничений отсутствует |
| [whamm](https://github.com/ejrgilbert/whamm) | DSL в духе DTrace для инструментов и наблюдаемости Wasm | Не песочница, только наблюдаемость |
| [splicer](https://github.com/ejrgilbert/splicer) | Промежуточное ПО для композиции Wasm-компонентов | Интеграция с MCP не задокументирована |

**Wassette** — единственный инструмент здесь, который решает задачу напрямую. Файл политик в YAML объявляет, к каким путям файловой системы, сетевым хостам и переменным окружения имеет доступ каждый MCP-компонент. Базовый рантайм — [Wasmtime](https://wasmtime.dev/), который Microsoft описывает как обеспечивающий «изолированность браузерного уровня». Эта формулировка избрана намеренно: современные браузеры выполняют недоверенный сторонний код в Wasm с той же степенью изоляции — это значимая гарантия, но не то же самое, что сертифицированная граница корпоративной безопасности.

Примечание об CVE Wasmtime: у рантайма есть подтверждённая история уязвимостей, позволяющих вырваться из песочницы, в том числе CVE-2026-34971 (некорректная компиляция в Cranelift на aarch64 при включённом wasm_memory64, исправлена в 36.0.7 / 42.0.2 / 43.0.1). Если вы рассматриваете этот подход, следите за [рекомендациями по безопасности Bytecode Alliance](https://github.com/bytecodealliance/wasmtime/security/advisories) напрямую.

### Что изоляция на Wasm не покрывает

Этот слой изоляции управляет доступом инструментов MCP на уровне ОС. Он не предоставляет:

- Учёт использования токенов и отслеживание затрат (для этого используйте LiteLLM Gateway)
- Журналы аудита или прослеживаемость (используйте OpenTelemetry / Grafana)
- Рабочие процессы согласования MCP по всей организации (см. [enterprise-governance.md §3](./enterprise-governance.md#3-mcp-governance-workflow))

Это взаимодополняющие механизмы защиты, а не замены друг друга.

### Когда стоит следить за этой областью

Если ваша модель угроз включает скомпрометированные или сторонние MCP-серверы с непредсказуемым доступом к файловой системе, изоляция на базе Wasm — верное архитектурное направление. Для большинства команд сегодня практичный путь — рабочий процесс согласования из enterprise-governance.md в сочетании с изоляцией окружения на базе Docker. Пересмотрите это решение, когда Wassette выпустит релиз, готовый к production.

---

## 8. Антипаттерны

| Антипаттерн | Чем он опасен | Что делать вместо этого |
|-------------|-------------------|------------|
| `--dangerously-skip-permissions` без песочницы | Агент получает неограниченный доступ к файловой системе, сети и Docker хоста | Используйте песочницу как границу безопасности |
| Считать контейнеры равнозначными виртуальным машинам | Контейнеры разделяют ядро хоста. Побег из контейнера раскрывает хост. | Для сильной изоляции используйте решения на микро-ВМ (Docker Sandboxes, E2B, Sprites) |
| Монтировать всю файловую систему в песочницу | Обесценивает саму цель изоляции: агент получает доступ к учётным данным, SSH-ключам и т. п. | Монтируйте только каталог рабочей области проекта |
| Разрешать `*` в сетевых политиках | Агент может выкачать данные на любой эндпоинт | Используйте режим denylist с явными разрешениями |
| Пропускать проверку `git diff` после запуска в песочнице | Автономный агент мог внести нежелательные изменения | Всегда просматривайте разницы перед коммитом кода, созданного в песочнице |
| Воспринимать песочницу как повод пропустить код-ревью | Изоляция защищает хост, а не качество кода | Песочница и код-ревью взаимодополняемы, а не взаимозаменяемы |

---

## См. также

- [AI Design Patterns: Bulkhead](../core/ai-design-patterns.md#bulkhead): контекст под-агентов и изоляция worktree как паттерн отказоустойчивости
- [architecture.md](../core/architecture.md): уровень 4 (архитектура под-агентов) и модель разрешений
- [security-hardening.md](./security-hardening.md): проверка MCP, защита от инъекций, отслеживание CVE
- [code.claude.com/docs/en/sandboxing](https://code.claude.com/docs/en/sandboxing): официальная документация по песочницам Claude Code
- [docs.docker.com/ai/sandboxes/](https://docs.docker.com/ai/sandboxes/): документация Docker Sandboxes
