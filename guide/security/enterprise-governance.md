---
title: "Enterprise AI Governance for Claude Code"
description: "Org-level governance for teams deploying Claude Code at scale: usage charters, MCP approval workflows, guardrail tiers, and compliance"
tags: [security, enterprise, governance, compliance]
---

> 🇷🇺 Неофициальный перевод на русский. Оригинал: [guide/security/enterprise-governance.md](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/security/enterprise-governance.md) — Florian Bruniaux, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.ru). Перевод машинный (Qwen) с выборочной вычиткой; при расхождении верен оригинал.


# Корпоративное управление ИИ для Claude Code

> **Аудитория**: технические лиды, руководители разработки, специалисты по безопасности, внедряющие Claude Code в командах.
>
> **Область**: управление на уровне организации (политики, рабочие процессы согласования, уровни, комплаенс). Индивидуальная безопасность разработчика (защита от инъекций, проверка MCP, CVE) описана в [security-hardening.md](./security-hardening.md). Шесть безусловных правил для продакшена — в [production-safety.md](./production-safety.md).

---

<a id="tldr"></a>

## Коротко

**Разрыв в управлении**: документация по безопасности Claude Code описывает, что должен делать отдельный разработчик. В ней не рассматривается, что происходит, когда инструментом пользуется вся организация: 50 разработчиков, разные профили риска, общая политика отсутствует.

**О чем эта глава**:

| Раздел | Что вы получите |
|---------|------------------|
| [Локальное против общего](#1-local-vs-shared-the-governance-split) | Матрица риска + рамка принятия решений |
| [Хартия использования ИИ](#2-ai-usage-charter) | Компактный шаблон, готовый к адаптации |
| [Управление MCP](#3-mcp-governance-workflow) | Рабочий процесс согласования + реестр YAML |
| [Уровни защитных барьеров](#4-guardrail-tiers) | 4 готовых уровня, settings.json для копирования |
| [Политика в масштабе](#5-policy-enforcement-at-scale) | Развёртывание, онбординг, гейты CI/CD |
| [Аудит и комплаенс](#6-audit-compliance--governance-structure) | Что на самом деле спрашивают аудиторы SOC2/ISO27001 |

---

<a id="1-local-vs-shared-the-governance-split"></a>

## 1. Локальное против общего: разделение управления

Управление должно определяться доступом к данным, учетными данными, действиями и средой выполнения. Локальная копия репозитория может содержать продуктовые учетные данные или данные клиентов, а общий репозиторий — только публичные примеры. Само по себе расположение ничего не говорит об уровне риска.

### 1.1 Матрица риска

| Измерение | Локальное использование | Общее использование |
|-----------|-------------|--------------|
| **Экспозиция данных** | Любые данные, доступные сессии | Любые данные, доступные сессии |
| **Радиус поражения** | Зависит от учетных данных, файловой системы, сети и инструментов | Зависит от учетных данных, файловой системы, сети и инструментов |
| **Подотчетность** | Именной оператор и применимая политика организации | Именные владельцы и применимая политика организации |
| **Воспроизводимость** | Сохраненные сессии могут существовать; проверьте условия хранения и доступа | Настройте и проверьте требуемый аудиторский след |
| **Область комплаенса** | Определяется данными и обязательствами по их обработке | Определяется данными и обязательствами по их обработке |
| **Дрейф конфигурации** | Проверяйте активные личные, проектные и управляемые источники | Проверяйте активные источники и развернутую политику |

### 1.2 Что можно и что нельзя контролировать

**Конфигурация репозитория распространяет базовый уровень**: делитесь проектными инструкциями, поддерживаемыми настройками, хуками и проектными определениями MCP в `.mcp.json`. Оставьте проверки CI независимыми гейтами. Файл в репозитории — это не общекорпоративная блокировка политикой.

**Управляемые средства обеспечивают применение политики внутри Claude Code**: разворачивайте поддерживаемые управляемые настройки и управляемые ограничения MCP на охваченных аккаунтах или хостах. Проверяйте, какая политика активна, с помощью `/status` и пробуйте заблокированные действия. Некоторые значения, например модель по умолчанию, остаются значениями по умолчанию; когда выбор нужно ограничить, используйте документированный ключ ограничения. [Управляемое развертывание](https://code.claude.com/docs/en/managed-settings#what-a-developer-can-change).

**За пределами этой границы**: неуправляемые устройства, другие API-клиенты и локальные администраторы могут требовать отдельных мер контроля личности, конечной точки, сети и учетных данных. Не заявляйте об управлении этими поверхностями на основании файла в репозитории.

### 1.3 Рамка принятия решений: когда нужно управление

Что следует ниже — предлагаемая организационная рамка, а не уровни продукта. Применяйте меры контроля исходя из используемых данных и выполняемых действий; проверяйте фактическую политику в каждой среде.

```
What are you governing?
│
├─ Personal dev workflow (local, throwaway code)
│   └─ Minimal: CLAUDE.md guidelines + basic hooks
│
├─ Team codebase (shared repo, not production)
│   └─ Standard: shared config + managed policy where required + PR gates
│
├─ Production system (customer-facing, real data)
│   └─ Strict: full tier config + approval workflow + audit log
│
└─ Regulated environment (HIPAA, SOC2, PCI, finance)
    └─ Regulated: all of above + compliance audit trail
```

---

<a id="2-ai-usage-charter"></a>

## 2. Хартия использования ИИ

Хартия использования отвечает на главный вопрос: «Что нам разрешено делать с Claude Code в этой компании?» Без нее каждая команда отвечает по-своему, и оценка риска получается несогласованной.

Это пример политики, который нужно адаптировать вместе с владельцами, ответственными за ваши данные, контракты и системы. Он не устанавливает прав тарифа и не является требованием юридического комплаенса.

### 2.1 Компактный шаблон хартии

Скопируйте это в `docs/ai-usage-charter.md` вашей организации и адаптируйте. Приведенные ниже варианты классификации, периодичность пересмотра и согласования — примеры организационных решений:

```markdown
# AI Coding Tools Usage Charter

**Applies to**: Claude Code (and any AI coding assistant)
**Effective date**: [DATE]
**Owner**: Engineering Lead / CTO
**Review cadence**: Quarterly

---

## Approved Tools

| Tool | Scope | Data Classification |
|------|-------|---------------------|
| Organization-approved Claude Code account and processing route | Approved dev work | Approved classifications only |
| Personal accounts | Personal public work only | PUBLIC only |
| [Other approved tools] | [Scope] | [Classification] |

---

## Data Classification Rules

| Classification | Examples | Allowed with Claude Code? |
|----------------|----------|--------------------------|
| **PUBLIC** | Open source, public docs | Yes, subject to action permissions |
| **INTERNAL** | Internal tools, non-sensitive code | Only on an approved processing route |
| **CONFIDENTIAL** | Internal business secrets, non-regulated IP | Only when contracts, retention, and controls are approved |
| **RESTRICTED** | Customer PII, PCI card data, PHI, credentials | Prohibited under this example charter |

**Hard rule**: RESTRICTED data never enters an AI context window. Not in prompts, not in files Claude reads, not as examples. Remove restricted data from the execution environment and apply validated tool, filesystem, network, and credential controls. Instruction text alone is insufficient.

---

## Approved Use Cases

- Code completion, review, refactoring
- Test generation
- Documentation drafting
- Debugging and root cause analysis
- Architecture analysis (internal systems only)
- CLI scripting and automation

---

## Prohibited Use Cases

- Processing payment card data (PCI scope)
- Generating code that handles raw PHI without security review
- Autonomous deployment to production without human approval
- Using personal AI accounts for CONFIDENTIAL or higher data
- Sharing customer data in prompts as examples

---

## Who Approves What

| Action | Approver |
|--------|---------|
| Add new MCP server to team config | Tech Lead + Security review |
| Enable Claude Code in new project | Team Lead |
| Use Enterprise features (Zero Trust, SSO) | IT/Security team |
| Exception to any charter rule | Engineering Director |

---

## Compliance Obligations

By using Claude Code on company systems, you agree to:
1. Follow this charter
2. Report suspected data exposure to security@[company] within 24h
3. Not circumvent governance controls (hooks, permission deny rules)
4. Participate in quarterly access reviews

---

**Charter violations**: Follow standard disciplinary process. First occurrence: coaching. Repeated or severe: escalation.
```

### 2.2 Классификация данных и настройки Claude Code

Эти правила разрешений — отправной пример для встроенных инструментов, а не полное удержание данных. Программы оболочки и MCP-серверы получают доступ к данным другими путями. Используйте средства ОС и узко ограниченные по области учетные данные, затем проверяйте косвенные чтения и исходящий сетевой трафик. [Границы разрешений](https://code.claude.com/docs/en/permissions#how-permissions-interact-with-sandboxing).

```json
{
  "permissions": {
    "deny": [
      "Read(./**/*.pem)",
      "Read(./**/*.key)",
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(./secrets/**)",
      "Read(**/credentials*)",
      "Bash(cat .env*)",
      "Bash(printenv*)",
      "Bash(env)"
    ]
  }
}
```

```markdown
<!-- CLAUDE.md — data handling rules -->
## Data Handling

**NEVER** read, reference, or include in output:
- Files matching: .env, *.pem, *.key, credentials.*, secrets/
- Customer PII fields (fields named: email, phone, ssn, dob, card_*)
- Credentials or API keys (even masked/redacted examples)

If you encounter restricted data while reading a file, stop and inform the user.
Do not proceed until explicitly told to skip that content.
```

### 2.3 Распространение настроек на команду

Написать хартию недостаточно: разработчики должны реально работать с правильной конфигурацией. Используйте взаимодополняющие механизмы, у каждого — своя область:

**Общий settings.json в репозитории команды**

Коммитьте поддерживаемые проектные настройки в `.claude/settings.json`. Проверяйте область каждого ключа и требования доверия к рабочей области: сам по себе клон репозитория активирует не все возможные настройки. [Область проектных настроек](https://code.claude.com/docs/en/settings#a-committed-key-doesnt-reach-teammates).

```json
{
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(./**/*.key)",
      "Bash(curl *)",
      "Bash(wget *)"
    ]
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/dangerous-actions-blocker.sh"
          }
        ]
      }
    ]
  }
}
```

Локальные настройки могут менять обычные проектные значения по умолчанию без отслеживаемого изменения. Правила разрешений deny/ask объединяются между источниками, а не подчиняются обычному приоритету скалярных значений. Для обязательных ограничений используйте управляемую политику и проверяйте результат. Пример предполагает, что указанный исполняемый хук существует и протестирован; его шаблоны Bash блокируют не все сетевые пути. [Приоритет настроек](https://code.claude.com/docs/en/settings#settings-precedence), [настройка хуков](https://code.claude.com/docs/en/hooks#hook-locations).

**Общий CLAUDE.md для правил поведения**

Используйте проектный `CLAUDE.md`, чтобы распространять стандарты кодирования и объяснять политику обработки данных. Он задает ориентир для модели, но не обеспечивает обязательных ограничений на инструменты. Шаблон хартии — в §2.2 [?].

**Административные средства Anthropic Team и Enterprise**

Разворачивайте управляемые средства, доступные для вашей организации и клиента. Администрирование API Console, настройки организации claude.ai и политика хоста — разные поверхности; проверяйте, какая из них доходит до сессии. Ограничения организации требуют поддерживаемых ключей политики, доставки на нужный аккаунт или хост и проверки во время выполнения. [Механизмы развертывания](https://code.claude.com/docs/en/managed-settings).

Общая конфигурация репозитория остается полезной для проектных значений по умолчанию. Она дополняет управляемую политику и меры контроля среды выполнения.

---

<a id="3-mcp-governance-workflow"></a>

## 3. Рабочий процесс управления MCP

Индивидуальная проверка MCP (пятиминутный аудит) описана в [security-hardening.md §1.1](./security-hardening.md#11-mcp-vetting-workflow). Этот раздел посвящен организационному рабочему процессу: как новые MCP согласуются, разворачиваются и контролируются в вашей команде.

### 3.1 Рабочий процесс согласования

Это пример организационного процесса. Названия сервера, показателя популярности или отсутствия рекомендации недостаточно, чтобы считать сервер безопасным.

```
Developer requests MCP
        |
        v
[1] Record source, exact version, use case, data flow, credentials
        |
        v
[2] Review code/provenance, dependencies, advisories, permissions,
    tool descriptions, network access, and representative behavior
        |
        +-- Evidence insufficient --> Hold or reject
        |
        v
[3] Approve a bounded scope and reviewed version
    Record owner, decision evidence, and review triggers
        |
        v
[4] Distribute project definitions via .mcp.json
    Deploy managed MCP policy where restrictions must be enforced
    Verify the active policy and blocked actions
        |
        v
[5] Monitor advisories and behavior; re-review changes
    Update approval before deploying a changed version or scope
```

Интервалы пересмотра и правила устаревания задавайте как организационную политику. Не одобряйте патч автоматически только потому, что его номер версии выглядит как небольшое изменение. [Managed MCP configuration](https://code.claude.com/docs/en/mcp#managed-mcp-configuration).

### 3.2 Формат реестра MCP

Ведите реестр вроде `.claude/mcp-registry.yaml` в общем конфигурационном репозитории. Claude Code штатно не контролирует этот пользовательский YAML. Приведённые ниже значения — заполнители, которые нужно заменить реальным обзором, а не подтверждённые одобрения или готовые привязки версий:

```yaml
# .claude/mcp-registry.yaml
# Approved MCP servers for [Organization Name]
# Last updated: [REVIEW_DATE]
# Reviewer: [Name, Role]

metadata:
  review_cycle: quarterly
  next_review: "NEXT_REVIEW_DATE"
  owner: "platform-team@company.com"

approved:
  - name: context7
    version: "REVIEWED_VERSION"
    source: "https://github.com/upstash/context7"
    approved_by: "john.doe@company.com"
    approved_date: "REVIEW_DATE"
    expires: "EXPIRY_DATE"
    data_scope: PUBLIC
    risk: LOW
    rationale: "Documentation lookup; review outbound queries and credentials."
    config:
      command: npx
      args: ["-y", "@upstash/context7-mcp@REVIEWED_VERSION"]

  - name: sequential-thinking
    version: "REVIEWED_VERSION"
    source: "https://github.com/modelcontextprotocol/servers"
    approved_by: "jane.smith@company.com"
    approved_date: "REVIEW_DATE"
    expires: "EXPIRY_DATE"
    data_scope: INTERNAL
    risk: LOW
    rationale: "Reference implementation; verify code and restrict network access."
    config:
      command: npx
      args: ["-y", "@modelcontextprotocol/server-sequential-thinking@REVIEWED_VERSION"]

  - name: internal-db-readonly
    version: "REVIEWED_VERSION"
    source: "internal"
    approved_by: "security@company.com"
    approved_date: "REVIEW_DATE"
    expires: "EXPIRY_DATE"  # shorter expiry for higher risk
    data_scope: CONFIDENTIAL
    risk: MEDIUM
    rationale: "Read-only replica access. No PII tables in allowlist."
    restrictions:
      - "Read-only credentials only"
      - "No access to users, payments, or audit tables"
    config:
      command: npx
      args: ["-y", "@company/db-mcp@REVIEWED_VERSION"]

pending_review:
  - name: github-mcp
    requested_by: "dev@company.com"
    requested_date: "REVIEW_DATE"
    use_case: "PR automation"
    status: under_review

denied:
  - name: browser-automation-mcp
    denied_date: "REVIEW_DATE"
    reason: "Full browser access with no scope restriction. Risk too high."
```

### 3.3 Принуждение к реестру через хук

Для обязательных ограничений используйте managed MCP configuration. Пример ниже — лишь диагностическое предупреждение для карты `mcpServers` верхнего уровня в `~/.claude.json`; он пропускает другие области, проектные записи, плагины, коннекторы и определения из командной строки. Он не способен проверить итоговый набор активных серверов. Перед использованием рассмотрите и протестируйте любой хук; отдельный [пример governance-хука](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/examples/hooks/bash/governance-enforcement-hook.sh) тоже требует проверки под ваше развёртывание.

```bash
#!/bin/bash
# .claude/hooks/governance-check.sh
# Event: SessionStart
# Warns on one stored MCP map; does not inventory active servers

REGISTRY=".claude/mcp-registry.yaml"
SETTINGS="${HOME}/.claude.json"

if [[ ! -f "$REGISTRY" ]]; then
  exit 0  # No registry = no enforcement (opt-in governance)
fi

# Check for unapproved MCPs (requires yq and jq)
if command -v jq &>/dev/null && command -v yq &>/dev/null; then
  ACTIVE=$(jq -r '.mcpServers | keys[]' "$SETTINGS" 2>/dev/null)
  APPROVED=$(yq e '.approved[].name' "$REGISTRY" 2>/dev/null)

  for mcp in $ACTIVE; do
    if ! echo "$APPROVED" | grep -q "^${mcp}$"; then
      echo "GOVERNANCE WARNING: MCP '${mcp}' is not in approved registry."
      echo "Submit a request at: https://your-internal-wiki/mcp-requests"
      echo "Session continues — please remediate within 48 hours."
    fi
  done
fi

exit 0
```

**Примечание**: Этот пример всегда продолжает сессию, в том числе когда его зависимости отсутствуют. Это не механизм принуждения и не шлюз согласования. Используйте развёрнутые средства managed MCP и проверяйте их покрытие для используемых клиентских поверхностей.

### 3.4 На горизонте: изоляция инструментов MCP на уровне исполнителя

Помимо рабочих процессов согласования, перспективный подход изолирует доступ каждого инструмента MCP к ОС во время выполнения через WebAssembly. Такие инструменты, как [Wassette](https://github.com/microsoft/wassette), запускают MCP-серверы как компоненты Wasm с доступом к файловой системе и сети по умолчанию запрещённым и объявленным в YAML. Ни один из этих инструментов не готов к продакшену по состоянию на середину 2026 года, но за ними стоит следить, если ваша модель рисков включает сторонние MCP-серверы с непредсказуемой областью привилегий. Полное покрытие: [sandbox-isolation.md §7b](./sandbox-isolation.md#7b-webassembly-based-mcp-tool-sandboxing-experimental).

### 3.5 Под наблюдением: Executor, паттерн реестра как продукт

Описанный выше рабочий процесс от §3.1 до §3.3 (отправка, обзор, регистрация, принуждение хуком) — ручное решение задачи, которую автоматизировать пытается растущая категория инструментов: единый каталог одобренных интеграций, общий для всех подключающихся агентов, а не по реестру на команду или на инструмент.

[Executor](https://github.com/UsefulSoftwareCo/executor) (MIT, `1.4.0-beta.0`) — самый наглядный текущий пример. Интеграция объявляется один раз (спецификация OpenAPI, конечная точка GraphQL, существующий MCP-сервер), оборачивается в соединение, идентифицируемое кортежем `(scope, integration, name)`, так что одна интеграция может держать несколько аутентифицированных аккаунтов, и каждый инструмент проходит через те же три состояния, которые в этом разделе уже названы по именам: allow, require approval, block. Соответствие формату реестра из §3.2 почти одно к одному: интеграция соответствует полям `source` и `config` записи реестра, соединение — именованному аутентифицированному экземпляру этой записи, а состояния политики — полю `risk` реестра, обобщённому для каждого инструмента, а не для каждого сервера. Дальше ручной версии здесь шаг в обращении с самим секретом: соединение никогда не хранит секрет в открытом виде, только ссылку (`op://`, `keychain://`, `env://`, `vault://`), которую провайдер разрешает в момент вызова за прокси, так что секрет не может появиться в схеме инструмента или в ответе MCP даже случайно. Эквивалентного поля в формате реестра §3.2 нет; обработка секретов в том паттерне по-прежнему зависит от того менеджера секретов, который лежит под `.claude/settings.json`.

Компромисс реален, и взвешивать его нужно против зрелости самого реестра, а не против рекламных обещаний Executor. Проект одного человека (93% коммитов сделаны одним участником, измерено 29.07.2026) на версии до 1.0 — это иной профиль риска, чем YAML-файл, которым владеет ваша собственная команда и который можно прочесть от начала до конца за десять минут. Относитесь к Executor как к тому, к чему со временем сходится самодельный реестр, когда ему потребуются общий доступ для нескольких агентов и непрямая работа с учётными данными, а не как с готовой заменой описанного выше рабочего процесса. Полная оценка, включая разрыв между видением и выпущенным кодом и деталь bus-factor: [`docs/resource-evaluations/executor-integration-governance-layer.md`](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/docs/resource-evaluations/executor-integration-governance-layer.md).

---

<a id="4-guardrail-tiers"></a>

## 4. Уровни guardrail

Преднастроенные уровни guardrail для четырёх распространённых сценариев. Подходящий уровень адаптируйте под `.claude/settings.json` и `CLAUDE.md` вашего проекта. Эти примеры требуют, чтобы упомянутые скрипты хуков были установлены и протестированы. Корректный JSON и структура хука ещё не означают корректного поведения в плане безопасности.

### Уровень 1: Starter

**Когда**: маленькая команда (<5), внутренние проекты, никаких продакшен-данных, низкие требования к соответствию нормам.

```json
{
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(./**/*.key)",
      "Read(./**/*.pem)"
    ]
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "bash \"$HOME/.claude/hooks/dangerous-actions-blocker.sh\""
          }
        ]
      }
    ]
  }
}
```

```markdown
<!-- CLAUDE.md additions — Starter tier -->
## Security Basics
- Never read .env files or credential files
- Ask before running destructive commands (DROP, DELETE, rm -rf)
- Follow the codebase's existing patterns
```

**Затраты**: 10 минут на настройку. Покрывает основы.

### Уровень 2: Standard

**Когда**: команда 5–20 человек, код рядом с продакшеном, немного чувствительных данных, жёстких требований к соответствию нормам нет.

```json
{
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(./**/*.key)",
      "Read(./**/*.pem)",
      "Read(./secrets/**)",
      "Bash(cat .env*)",
      "Bash(printenv*)",
      "Edit(docker-compose.yml)",
      "Edit(.github/workflows/**)",
      "Edit(terraform/**)"
    ]
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "bash \"$HOME/.claude/hooks/dangerous-actions-blocker.sh\""
          }
        ]
      },
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "bash \"$CLAUDE_PROJECT_DIR/.claude/hooks/prompt-injection-detector.sh\""
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "bash \"$HOME/.claude/hooks/output-secrets-scanner.sh\""
          }
        ]
      }
    ],
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "bash \"$CLAUDE_PROJECT_DIR/.claude/hooks/governance-check.sh\""
          }
        ]
      }
    ]
  }
}
```

```markdown
<!-- CLAUDE.md additions — Standard tier -->
## Production safety
- Infrastructure files (docker-compose, terraform, CI/CD) are locked.
  Request permission before modifying.
- New dependencies require Tech Lead approval. Do not run npm install <pkg>.
- Database destructive operations (DROP, DELETE, TRUNCATE) require backup confirmation.

## Code review gate
- All AI-generated code touching auth, payments, or data access must be flagged
  with a "AI-generated: review required" comment in the PR description.
```

**Затраты**: 30–45 минут на настройку. Подходит большинству команд.

### Уровень 3: Strict

**Когда**: команда 20+ человек, критичные продакшен-системы, данные клиентов, неофициальные ожидания по соответствию нормам.

```json
{
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(./.env.local)",
      "Read(./**/*.key)",
      "Read(./**/*.pem)",
      "Read(./secrets/**)",
      "Read(**/credentials*)",
      "Bash(cat .env*)",
      "Bash(printenv*)",
      "Bash(env)",
      "Bash(npm install *)",
      "Bash(pnpm add *)",
      "Bash(pip install *)",
      "Edit(docker-compose.yml)",
      "Edit(docker-compose.prod.yml)",
      "Edit(.github/workflows/**)",
      "Edit(terraform/**)",
      "Edit(kubernetes/**)",
      "Edit(prisma/schema.prisma)"
    ]
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "bash \"$HOME/.claude/hooks/dangerous-actions-blocker.sh\""
          },
          {
            "type": "command",
            "command": "bash \"$HOME/.claude/hooks/velocity-governor.sh\""
          }
        ]
      },
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "bash \"$CLAUDE_PROJECT_DIR/.claude/hooks/prompt-injection-detector.sh\""
          },
          {
            "type": "command",
            "command": "bash \"$CLAUDE_PROJECT_DIR/.claude/hooks/unicode-injection-scanner.sh\""
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "bash \"$HOME/.claude/hooks/output-secrets-scanner.sh\""
          }
        ]
      },
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "bash \"$CLAUDE_PROJECT_DIR/.claude/hooks/session-logger.sh\""
          }
        ]
      }
    ],
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "bash \"$CLAUDE_PROJECT_DIR/.claude/hooks/governance-check.sh\""
          },
          {
            "type": "command",
            "command": "bash \"$HOME/.claude/hooks/mcp-config-integrity.sh\""
          }
        ]
      }
    ]
  }
}
```

```markdown
<!-- CLAUDE.md additions — Strict tier -->
## Security posture: STRICT

You are operating in a strict security environment. Follow these rules without exception.

### Locked files
These files cannot be modified without explicit permission in this conversation:
- docker-compose.yml, Dockerfile, .github/workflows/**, terraform/**, kubernetes/**
- prisma/schema.prisma (database schema)
- Any file in /src/auth/, /src/payments/, /src/crypto/

### Dependency protocol
Before adding any dependency:
1. State the dependency name and purpose
2. List 2+ alternatives considered
3. Wait for explicit approval before running any install command

### Data access protocol
Before reading any file not in the project root:
1. State the file path and why you need it
2. Wait for approval if the path looks sensitive

### AI attribution
All code blocks you generate must be prefixed with `// AI-generated` in PRs.
Tests generated by AI must include `// AI-generated test` comment.
```

**Затраты**: 1–2 часа на настройку. Подходит большинству продакшен-команд.

### Уровень 4: Regulated

**Когда**: финансы, здравоохранение, регулируемые отрасли. Требуется соответствие HIPAA, SOC2, PCI, ISO27001.

Этот уровень добавляет специфичные для соответствия нормы меры поверх Strict.

```json
{
  "permissions": {
    "deny": [
      "Read(./.env*)",
      "Read(./**/*.key)",
      "Read(./**/*.pem)",
      "Read(./secrets/**)",
      "Read(**/credentials*)",
      "Read(**/patient*)",
      "Read(**/phi*)",
      "Read(**/pii*)",
      "Read(**/card*)",
      "Read(**/ssn*)",
      "Bash(cat .env*)",
      "Bash(printenv*)",
      "Bash(env)",
      "Bash(npm install *)",
      "Bash(pnpm add *)",
      "Bash(pip install *)",
      "Bash(curl *)",
      "Bash(wget *)",
      "Edit(docker-compose*.yml)",
      "Edit(.github/workflows/**)",
      "Edit(terraform/**)",
      "Edit(kubernetes/**)",
      "Edit(prisma/schema.prisma)",
      "Edit(**/auth/**)",
      "Edit(**/crypto/**)",
      "Edit(**/encryption/**)"
    ]
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "bash \"$HOME/.claude/hooks/dangerous-actions-blocker.sh\""
          },
          {
            "type": "command",
            "command": "bash \"$HOME/.claude/hooks/velocity-governor.sh\""
          }
        ]
      },
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "bash \"$CLAUDE_PROJECT_DIR/.claude/hooks/prompt-injection-detector.sh\""
          },
          {
            "type": "command",
            "command": "bash \"$CLAUDE_PROJECT_DIR/.claude/hooks/unicode-injection-scanner.sh\""
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": ".*",
        "hooks": [
          {
            "type": "command",
            "command": "bash \"$HOME/.claude/hooks/output-secrets-scanner.sh\""
          },
          {
            "type": "command",
            "command": "bash \"$CLAUDE_PROJECT_DIR/.claude/hooks/session-logger.sh\""
          }
        ]
      }
    ],
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "bash \"$CLAUDE_PROJECT_DIR/.claude/hooks/governance-check.sh\""
          },
          {
            "type": "command",
            "command": "bash \"$HOME/.claude/hooks/mcp-config-integrity.sh\""
          }
        ]
      }
    ]
  }
}
```

```markdown
<!-- CLAUDE.md additions — Regulated tier -->
## Compliance mode: [HIPAA | SOC2 | PCI] — ACTIVE

You are operating under regulatory compliance requirements. These rules are non-negotiable.

### Prohibited data
NEVER include in your output, suggestions, or examples:
- PHI (patient health information), PII (names, emails, phones in customer context)
- Card numbers, CVVs, bank accounts
- SSNs, tax IDs, government IDs
- Raw authentication tokens, session cookies, API keys

### Mandatory review gates
These changes require human approval BEFORE code is committed:
- Any change to authentication or authorization logic
- Any change to encryption or key management
- Any database migration
- Any new external API integration

### Audit trail
Every session operating on regulated data must have:
- User ID noted at session start ("This session is for: [your-email]")
- Task description at session start ("Task: [brief description]")
- Checkpoint comment at natural breakpoints

### AI attribution (mandatory for regulated)
All AI-generated code must include:
- `// AI-generated: [date] [model] [reviewer]` comment
- PR description must include AI disclosure section
```

**Дополнительный инструмент для регулируемых сред**: Рассмотрите Entire CLI для аудиторских свидетельств уровня сессии (контрольные точки, привязанные к коммитам); шлюзы согласования слияний требуют его хостинг-фордж. Подробности и чек-лист приёмки — в [AI Traceability §5.1](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/ops/ai-traceability.md#51-entire-cli).

---

<a id="5-policy-enforcement-at-scale"></a>

## 5. Принуждение политик в масштабе

Иметь политику — не то же самое, что её соблюдать. В этом разделе рассказано, как действительно сделать governance устойчивым в команде из 10–100 разработчиков.

### 5.1 Распространение конфигурации

**Основной принцип**: Конфигурация governance живёт в репозитории, а не на отдельных машинах.

```
your-org-config/                 ← separate "platform config" repo
├── .claude/
│   ├── settings.json            ← shared settings (tier-based)
│   ├── mcp-registry.yaml        ← approved MCPs
│   ├── hooks/
│   │   ├── governance-check.sh  ← MCP registry check
│   │   ├── session-logger.sh    ← audit trail
│   │   └── velocity-governor.sh ← rate limiting
│   └── agents/
│       └── security-reviewer.md ← shared agent for code review
├── templates/
│   ├── CLAUDE.md.starter        ← per-tier CLAUDE.md templates
│   ├── CLAUDE.md.standard
│   ├── CLAUDE.md.strict
│   └── CLAUDE.md.regulated
└── scripts/
    └── setup-project.sh         ← bootstraps new project with correct tier
```

**Развёртывание нового проекта**:

```bash
#!/bin/bash
# scripts/setup-project.sh
# Usage: ./setup-project.sh [starter|standard|strict|regulated]

TIER=${1:-standard}
CONFIG_REPO="https://github.com/your-org/claude-code-config"

echo "Setting up Claude Code governance: $TIER tier"

# Create .claude directory
mkdir -p .claude/hooks

# Copy tier config
curl -s "$CONFIG_REPO/raw/main/templates/.claude/settings.${TIER}.json" \
  -o .claude/settings.json

# Copy CLAUDE.md template
curl -s "$CONFIG_REPO/raw/main/templates/CLAUDE.md.${TIER}" \
  -o CLAUDE.md

# Copy governance hooks
curl -s "$CONFIG_REPO/raw/main/hooks/governance-check.sh" \
  -o .claude/hooks/governance-check.sh
chmod +x .claude/hooks/governance-check.sh

echo "Done. Commit .claude/ and CLAUDE.md to your repo."
```

### 5.2 Чек-лист онбординга

Новый разработчик, приходящий в команду, которая использует Claude Code, должен выполнить этот чек-лист:

```markdown
## Claude Code onboarding checklist

### Setup (30 minutes)
- [ ] Install Claude Code: `curl -fsSL https://claude.ai/install.sh | bash` (native installer; `npm i -g @anthropic-ai/claude-code` also works)
- [ ] Configure global safety hooks: `./scripts/install-global-hooks.sh`
- [ ] Verify project config loads: `claude` then ask "What tier is this project?"
- [ ] Read the AI Usage Charter (link to your doc)
- [ ] Review approved MCP list: `.claude/mcp-registry.yaml`

### Security basics
- [ ] Confirm `~/.claude/settings.json` has no `permissions.allow` overrides
  that bypass project's deny rules
- [ ] Confirm no personal MCP servers running that access production data
- [ ] Know how to report a data exposure: security@[company]

### First week
- [ ] Complete one task with Claude Code (bug fix, small feature)
- [ ] Submit at least one PR with proper AI attribution section
- [ ] Flag any friction points to Tech Lead for config improvement

### Quarterly
- [ ] Participate in MCP registry review
- [ ] Review AI Usage Charter updates
- [ ] Confirm no personal config overrides in place
```

### 5.3 Проверка соответствия

Автоматическая периодическая проверка соответствия для обнаружения дрейфа конфигурации:

```bash
#!/bin/bash
# scripts/claude-governance-audit.sh
# Run weekly via CI/CD or cron

PASS=0
FAIL=0
WARN=0

check() {
  local name="$1"
  local result="$2"
  local severity="${3:-FAIL}"

  if [[ "$result" == "OK" ]]; then
    echo "  PASS: $name"
    ((PASS++))
  else
    echo "  $severity: $name — $result"
    [[ "$severity" == "FAIL" ]] && ((FAIL++)) || ((WARN++))
  fi
}

echo "=== Claude Code Governance Audit ==="
echo ""

# Check: settings.json present and committed
echo "1. Repository Config"
[[ -f ".claude/settings.json" ]] \
  && check "settings.json present" "OK" \
  || check "settings.json present" "Missing — team config not enforced" "FAIL"

git ls-files --error-unmatch .claude/settings.json &>/dev/null \
  && check "settings.json committed" "OK" \
  || check "settings.json committed" "Not tracked by git — won't apply to team" "WARN"

# Check: deny rules for secrets
echo ""
echo "2. Secret Protection"
if [[ -f ".claude/settings.json" ]]; then
  jq -e '.permissions.deny[]? | select(test("env|pem|key"))' \
    .claude/settings.json &>/dev/null \
    && check ".env protection rules" "OK" \
    || check ".env protection rules" "No deny rules for .env or key files" "FAIL"
fi

# Check: hooks installed and executable
echo ""
echo "3. Hook Stack"
for hook in ".claude/hooks/governance-check.sh"; do
  if [[ -f "$hook" ]]; then
    [[ -x "$hook" ]] \
      && check "$hook executable" "OK" \
      || check "$hook executable" "Not executable — run chmod +x $hook" "FAIL"
  else
    check "$hook present" "Missing" "WARN"
  fi
done

# Check: MCP registry present
echo ""
echo "4. MCP Governance"
[[ -f ".claude/mcp-registry.yaml" ]] \
  && check "MCP registry present" "OK" \
  || check "MCP registry present" "No registry — MCP usage ungoverned" "WARN"

# Check: CLAUDE.md present and committed
echo ""
echo "5. Documentation"
[[ -f "CLAUDE.md" ]] || [[ -f ".claude/CLAUDE.md" ]] \
  && check "CLAUDE.md present" "OK" \
  || check "CLAUDE.md present" "Missing — no project context for AI" "WARN"

echo ""
echo "=== Summary ==="
echo "  Passed:   $PASS"
echo "  Failed:   $FAIL (must fix)"
echo "  Warnings: $WARN (should fix)"
echo ""

[[ $FAIL -gt 0 ]] && exit 1 || exit 0
```

### 5.4 Ограничители на основе ролей

У разных разработчиков разный профиль риска. Настройте соответствующим образом параметры Claude Code.

**Подход: разделение на уровни по опыту/роли в CLAUDE.md**

```markdown
<!-- CLAUDE.md — role-aware guidelines -->
## Developer context

This is a [JUNIOR|SENIOR|LEAD] developer project context.

### If JUNIOR (< 1 year at company)
- Always confirm architecture decisions before implementing
- Do not modify database schemas, migrations, or auth code without pairing with a senior
- Every PR must have a human reviewer check the AI-generated sections explicitly
- Use /plan mode before implementing anything > 50 lines

### If SENIOR (1+ years at company)
- Standard review applies
- Can modify most files, but auth/payment/crypto still require lead review
- AI attribution in PRs required

### If LEAD/PRINCIPAL
- Full access, judgment-based restrictions
- Responsible for setting guardrail tier for their team projects
- Must conduct quarterly MCP registry review
```

**Подход: разный settings.json для каждой среды**

В CI/CD проверяйте путь к активному `settings.json` в начале конвейера, чтобы обеспечить нужный уровень. Claude Code читает `.claude/settings.json` из корня проекта, поэтому закоммитьте туда конфигурацию строгого уровня. CI всегда подхватит именно её, независимо от того, что настроено локально у разработчиков.

```bash
# In your CI pipeline setup step, verify the correct tier is committed
if ! grep -q '"Bash(curl \*)"' .claude/settings.json; then
  echo "ERROR: CI requires Regulated-tier settings.json (curl must be denied)"
  exit 1
fi
```

### 5.5 Контрольные точки CI/CD

Не пропускайте в production несовместимое с политиками использование ИИ:

```yaml
# .github/workflows/ai-governance.yml
name: AI Governance Check

on: [pull_request]

jobs:
  governance:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Check governance config present
        run: |
          if [[ ! -f ".claude/settings.json" ]]; then
            echo "::error::Missing .claude/settings.json — governance config required"
            exit 1
          fi

      - name: Check no credential access permissions
        run: |
          if jq -e '.permissions.allow[]? | select(test("env|pem|key|secret"))' \
            .claude/settings.json 2>/dev/null; then
            echo "::error::Dangerous permissions.allow detected — credentials may be exposed"
            exit 1
          fi

      - name: Run governance audit
        run: |
          chmod +x scripts/claude-governance-audit.sh
          ./scripts/claude-governance-audit.sh

      - name: Check AI attribution in PR description
        if: ${{ env.REQUIRE_AI_ATTRIBUTION == 'true' }}
        uses: actions/github-script@v7
        with:
          script: |
            const body = context.payload.pull_request.body || '';
            const hasAttribution = body.includes('AI') ||
                                   body.includes('Claude') ||
                                   body.includes('AI-generated');
            if (!hasAttribution) {
              core.warning('No AI attribution section found. Please disclose AI usage.');
            }
```

---

<a id="6-audit-compliance--governance-structure"></a>

## 6. Аудит, соответствие требованиям и структура управления

### 6.1 Что на самом деле спрашивают аудиторы SOC2 и ISO27001

Проверяя использование инструментов ИИ для разработки, аудиторы обычно ищут свидетельства действия следующих контролей:

| Вопрос аудитора | Что они хотят увидеть | Реализация в Claude Code |
|-----------------|----------------------|---------------------------|
| «Есть ли у вас политика использования ИИ-инструментов?» | Письменная хартия, подписанная/подтверждённая | `docs/ai-usage-charter.md` + чек-лист онбординга |
| «Как вы контролируете данные, отправляемые поставщикам ИИ?» | Классификация данных + технические контроли | `permissions.deny` для конфиденциальных файлов |
| «Как вы проверяете сторонние ИИ-компоненты?» | Процесс согласования + реестр | Реестр MCP + процесс одобрения |
| «Есть ли у вас след действий ИИ в журнале?» | Лог вызовов инструментов, accessed-файлы | JSONL-журналы сессий + `compliance-audit-logger.sh` |
| «Как вы проверяете код, созданный ИИ?» | Процесс код-ревью с раскрытием информации об ИИ | Шаблон PR + политика атрибуции |
| «Что происходит при инциденте?» | Процедура реагирования на инциденты | Существующий процесс IR + дополнения для ИИ |

**Для SOC2 конкретно**: релевантные критерии доверия (Trust Services Criteria) — CC6.1 (контроль логического доступа), CC6.3 (удаление доступа), CC7.1 (мониторинг) и CC9.2 (риски поставщиков). Управление Claude Code должно быть с ними согласовано.

**Для ISO27001 конкретно**: релевантные контроли Annex A включают A.8.3 (ограничение доступа к информации), A.8.24 (использование криптографии), A.8.25 (безопасный жизненный цикл разработки) и A.5.23 (информационная безопасность при использовании облачных сервисов).

### 6.2 Настройка журнала аудита

Сессии Claude Code уже записываются в `~/.claude/projects/<project>/*.jsonl`. Задача в том, чтобы сделать их:
1. Доступными постфактум (не потерянными, когда разработчик уходит)
2. Защищёнными от подделки (без возможности ретроактивного редактирования)
3. Пригодными для запросов при аудите

**Минимальный журнал аудита (без дополнительных инструментов)**:

```bash
#!/bin/bash
# .claude/hooks/compliance-audit-logger.sh
# Event: PostToolUse (all tools)
# Appends structured audit entries to a shared log

LOG_DIR="${COMPLIANCE_LOG_DIR:-/var/log/claude-audit}"
LOG_FILE="$LOG_DIR/$(date +%Y-%m-%d).jsonl"

mkdir -p "$LOG_DIR"

INPUT=$(cat)
TOOL=$(echo "$INPUT" | jq -r '.tool_name // "unknown"')
USER=$(whoami)
PROJECT=$(basename "$PWD")
TIMESTAMP=$(date -u +"%Y-%m-%dT%H:%M:%SZ")

echo "{\"timestamp\":\"$TIMESTAMP\",\"user\":\"$USER\",\"project\":\"$PROJECT\",\"tool\":\"$TOOL\"}" \
  >> "$LOG_FILE"
```

**Отправка журналов в неизменяемое хранилище** (рекомендуется для регулируемых сред):

```bash
# Daily: sync session logs to immutable bucket
aws s3 sync ~/.claude/projects/ \
  s3://your-audit-bucket/claude-sessions/$(whoami)/ \
  --storage-class GLACIER_INSTANT_RETRIEVAL \
  --exclude "*.tmp"
```

**Для свидетельств аудита на уровне сессий** рассмотрите Entire CLI. Он сохраняет промпты, стенограммы и затронутые файлы, связывает каждую контрольную точку с её коммитом через трейлер `Entire-Checkpoint` и хранит это в Git. Шлюзы согласования есть только в его хостинговом forge, а свидетельств соответствия SOC 2, ISO 27001, HIPAA или FedRAMP для Entire найти не удалось (27 октября 2026). Настройку и критерии оценки см. в [AI Traceability §5.1](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/ops/ai-traceability.md#51-entire-cli). Это один инструмент из нескольких возможных; оценивайте его с учётом ваших конкретных требований соответствия.

### 6.3 Комитет по управлению ИИ (краткая справка)

Для организаций, управляющих рисками ИИ в масштабе, лёгкий комитет по управлению ИИ даёт ту структуру ответственности, которую ждут аудиторы. Это механизм координации, а не узкое место.

**Минимальная структура** (работает для 10–100 разработчиков):

| Роль | Человек | Зона ответственности |
|------|--------|----------------|
| **Governance Lead** | Engineering Manager или Lead | Обновления политики, ежеквартальный обзор, эскалации |
| **Security Rep** | SecEng или DevSecOps | Обзор рисков MCP, реагирование на инциденты |
| **Dev Rep** | Старший разработчик по ротации (срок 3 месяца) | Обратная связь от разработчиков, баланс удобности |
| **Compliance Rep** | Юристы/комплаенс (только в регулируемых отраслях) | Хартия, соответствие нормативным требованиям |

**Ритм встреч**: ежеквартально (30 мин). Постоянная повестка:
1. Обзор реестра MCP: есть ли что добавить, убрать или пометить?
2. Разбор инцидентов: были ли ИИ-связанные события безопасности с прошлой встречи?
3. Обновления политики: нужны ли правки хартии?
4. Метрики: результаты аудита управления, состояние проверок соответствия

Подробные структуры комитетов по управлению ИИ, матрицы RACI и сопоставление с требованиями соответствия — в Whitepaper #11: Enterprise AI Governance (FR/EN).

### 6.4 Мониторинг соответствия

Слой наблюдаемости для управления описан в [observability.md](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/ops/observability.md). Для соответствия требованиям особенно актуальны эти запросы мониторинга:

```bash
# Which files did Claude access in the last 30 days?
# macOS: date -v-30d; Linux: date -d '30 days ago'
if [[ "$OSTYPE" == "darwin"* ]]; then
  SINCE=$(date -v-30d +%Y-%m-%d)
else
  SINCE=$(date -d '30 days ago' +%Y-%m-%d)
fi

find ~/.claude/projects/ -name "*.jsonl" -newer "$SINCE" | \
  xargs jq -r 'select(.type == "assistant") |
    .message.content[]? |
    select(.type == "tool_use" and .name == "Read") |
    .input.file_path' 2>/dev/null | sort -u

# Any access to sensitive patterns?
# (Run after the above, pipe through grep)
grep -E '\.(env|pem|key)$|secrets/|credentials'

# Bash commands run by Claude this week
if [[ "$OSTYPE" == "darwin"* ]]; then
  SINCE_WEEK=$(date -v-7d +%Y-%m-%d)
else
  SINCE_WEEK=$(date -d '7 days ago' +%Y-%m-%d)
fi

find ~/.claude/projects/ -name "*.jsonl" -newer "$SINCE_WEEK" | \
  xargs jq -r 'select(.type == "assistant") |
    .message.content[]? |
    select(.type == "tool_use" and .name == "Bash") |
    .input.command' 2>/dev/null | sort
```

---

## Краткая справка

### Выбор уровня

| Ваша ситуация | Уровень | Время настройки |
|----------------|------|------------|
| Побочный проект, личное использование | Starter | 10 мин |
| Небольшая команда, внутренний проект | Starter | 10 мин |
| Команда 5–20, любой production-код | Standard | 45 мин |
| Команда 20+, данные клиентов | Strict | 2 часа |
| Регулируемая отрасль (HIPAA/SOC2/PCI) | Regulated | Полдня |

### Уровни зрелости управления

| Зрелость | Что у вас есть | Чего не хватает |
|----------|---------------|----------------|
| **Ad hoc** | Каждый разработчик настраивает окружение сам | Последовательность, ответственность |
| **Basic** | Общий CLAUDE.md + settings.json | Управление MCP, журнал аудита |
| **Managed** | + реестр MCP + хуки | Отчётность о соответствии |
| **Compliant** | + журналы аудита + хартия + цикл ревью | Ничего критичного |
| **Audited** | + внешняя валидация + прослеживаемость | Ничего |

### Типичные ошибки

| Ошибка | Исправление |
|---------|-----|
| Управление только в `~/.claude` (личном) | Перенести в `.claude/` в репозитории |
| `permissions.allow` перекрывает командный `deny` | Раз в квартал пересматривать личную конфигурацию |
| Нет реестра MCP → каждый разработчик добавляет свои MCP | Начните реестр хотя бы с 3 записей |
| CLAUDE.md слишком длинный → Claude игнорирует правила | Держите до 8KB, расставляйте приоритеты критичных правил |
| Аудиторы запрашивают ИИ-журналы → ничего не сохранено | Настройте синхронизацию журналов сессий в S3 |

---

## См. также

- [Аудит разрешений агентов, согласований и зон ответственности за ревью](https://www.florian.bruniaux.com/services/audit/#governance), если нужно оценить, как эти механизмы работают в вашей организации.

- [Security Hardening](./security-hardening.md): безопасность для отдельного разработчика: CVE в MCP, защита от инъекций, аудит за 5 минут
- [Production Safety Rules](./production-safety.md): 6 неукоснительных правил для команд в production (порты, безопасность БД, блокировка инфраструктуры)
- [Data Privacy Guide](./data-privacy.md): какие данные Claude Code отправляет в Anthropic, политики хранения
- [AI Traceability](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/ops/ai-traceability.md): политики атрибуции, Entire CLI, git-ai, стандарты соответствия требованиям
- [Observability](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/ops/observability.md): мониторинг сессий, отслеживание расходов, запросы аудита активности
- [Adoption Approaches](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/roles/adoption-approaches.md): паттерны внедрения в команде, стратегии для CLAUDE.md
- [MCP Registry Template](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/examples/scripts/mcp-registry-template.yaml): готовый к использованию формат реестра
- [Governance Hook](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/examples/hooks/bash/governance-enforcement-hook.sh): хук, проверяющий конфигуляцию на соответствие политике
- [AI Usage Charter Template](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/examples/scripts/ai-usage-charter-template.md): шаблон устава, готовый к адаптации

---

## Ссылки

- [Liminal AI Enterprise Governance Guide](https://www.liminal.ai/blog/enterprise-ai-governance-guide): практическая реализация
- [Databricks AI Governance Framework](https://www.databricks.com/blog/practical-ai-governance-framework-enterprises): фреймворк корпоративного масштаба
- [Augmentcode AI Code Governance](https://www.augmentcode.com/guides/ai-code-governance-framework-for-enterprise-dev-teams): специально для команд разработки
- [Partnership on AI: Six Governance Priorities 2026](https://partnershiponai.org/resource/six-ai-governance-priorities/): фреймворки оценки, подотчётность
- [EU AI Act](https://www.europarl.europa.eu/doceo/document/TA-9-2024-0138_EN.html): требования к кнопке аварийного отключения (kill switch) для систем с высоким риском
- [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework): фреймворк управления рисками
- [SOC2 Trust Services Criteria](https://www.aicpa-cima.com/resources/download/2017-trust-services-criteria-with-revised-points-of-focus-2022): CC6.1, CC7.1, CC9.2

---

*Версия 1.0.0 | Март 2026 | Часть [Claude Code Ultimate Guide](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/README.md)*
