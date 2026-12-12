---
title: "Production Safety Rules"
description: "Non-negotiable safety rules for teams deploying Claude Code in production environments"
tags: [security, guide, devops]
---

> 🇷🇺 Неофициальный перевод на русский. Оригинал: [guide/security/production-safety.md](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/security/production-safety.md) — Florian Bruniaux, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.ru). Перевод машинный (Qwen) с выборочной вычиткой; при расхождении верен оригинал.


# Правила безопасности в production

> **Аудитория**: команды, разворачивающие Claude Code в production-средах.
> **Для занимающихся в одиночку**: вместо этого смотрите [Начало работы](../ultimate-guide.md#1-quick-start-day-1).

---

## Коротко (30 секунд)

**6 неукоснительных правил для production-команд**:

1. ✅ **Стабильность портов**: никогда не меняйте порты бэкенда и фронтенда
2. ✅ **Безопасность базы данных**: всегда делайте резервную копию перед разрушительными операциями
3. ✅ **Завершённость функций**: никогда не выкатывайте реализованные наполовину функции
4. ✅ **Блокировка инфраструктуры**: изменения Docker и переменных окружения требуют разрешения
5. ✅ **Безопасность зависимостей**: никаких новых зависимостей без одобрения
6. ✅ **Следование паттернам**: придерживайтесь соглашений, уже принятых в кодовой базе

---

## Когда применять эти правила

| Тип проекта | Применять эти правила? | Почему |
|--------------|------------------|-----|
| Обучение / учебные проекты | ❌ Нет | Слишком ограничивают для исследования |
| Одиночные прототипы | ❌ Нет | Накладные расходы того не стоят |
| Небольшие команды (2–3 человека), staging-среда | ⚠️ Частично | Только правила 1, 3 и 6 |
| Production-приложения, несколько разработчиков | ✅ Да | Все 6 правил |
| Регулируемые отрасли (HIPAA, SOC2) | ✅ Да + правила соответствия требованиям | Критично для безопасности |

---

## Правило 1: стабильность портов

### Проблема

Смена портов ломает:
- локальные среды разработки
- конфигурации Docker Compose
- конфигурации развёрнутых сервисов
- настройки у членов команды

**Реальный случай**: во время рефакторинга порт бэкенда сменили с 3000 на 8080. Все разработчики потеряли день на перенастройка локальных сред. Развёртывание на staging молча завершилось неудачей, потому что прокси nginx всё ещё указывал на 3000.

### Правило

**Никогда не меняйте порты бэкенда и фронтенда без явного разрешения команды.**

### Реализация

**Вариант A: запрет разрешения в `settings.json`**

```json
{
  "permissions": {
    "deny": [
      "Edit(docker-compose.yml:*ports*)",
      "Edit(package.json:*PORT*)",
      "Edit(.env.example:*PORT*)",
      "Edit(vite.config.ts:*port*)"
    ]
  }
}
```

**Вариант B: хук pre-commit**

```bash
# .claude/hooks/PreToolUse.sh
if [[ "$TOOL" == "Edit" ]]; then
    FILE=$(echo "$INPUT" | jq -r '.tool_input.file_path')
    CONTENT=$(echo "$INPUT" | jq -r '.tool_input.new_string')

    if [[ "$FILE" =~ (docker-compose|vite.config|package.json) ]] && \
       [[ "$CONTENT" =~ (port|PORT):[[:space:]]*[0-9] ]]; then
        echo "⚠️ BLOCKED: Port modification detected in $FILE"
        echo "Ports must remain stable across team. Request permission first."
        exit 2
    fi
fi
```

**Вариант C: ограничение в CLAUDE.md**

```markdown
## Port Configuration

**CRITICAL**: Ports are locked for team coordination.

Current ports:
- Frontend (Vite): 5173
- Backend (Express): 3000
- Database: 5432

To change ports:
1. Create RFC document in `/docs/rfcs/`
2. Get team approval (3+ reviewers)
3. Update all environments simultaneously
4. Notify team 48h in advance
```

### Крайние случаи

| Сценарий | Поведение |
|----------|----------|
| Добавление НОВОГО сервиса | OK (существующие не ломаются) |
| Смена порта в тестовой среде | OK (изолирована от разработки и production) |
| Конфликт портов на машине | Попросите пользователя разрешить его локально (.env.local) |

---

## Правило 2: безопасность базы данных

### Проблема

Случайное удаление в production = потеря данных.

**Реальные случаи**:
- `DELETE FROM users WHERE id = 123` → забыли `WHERE` → удалены все пользователи
- `DROP TABLE sessions` во время уборки → удалена таблица в production
- Откат миграции → потеря данных из-за отсутствия резервной копии

### Правило

**Всегда делайте резервную копию перед разрушительными операциями.**

Разрушительные операции:
- `DELETE FROM` (без `LIMIT 1`)
- `DROP TABLE`
- `TRUNCATE`
- `ALTER TABLE ... DROP COLUMN`
- миграции базы данных, которые нельзя откатить

### Реализация

**Вариант A: pre-tool хук с принудительным резервным копированием**

```bash
# .claude/hooks/PreToolUse.sh
#!/bin/bash
INPUT=$(cat)
TOOL=$(echo "$INPUT" | jq -r '.tool_name')

if [[ "$TOOL" == "Bash" ]]; then
    COMMAND=$(echo "$INPUT" | jq -r '.tool_input.command')

    # Detect destructive database operations
    if [[ "$COMMAND" =~ (DROP TABLE|DELETE FROM|TRUNCATE|ALTER.*DROP) ]]; then
        echo "🚨 BLOCKED: Destructive database operation detected"
        echo ""
        echo "Required steps:"
        echo "1. Create backup: pg_dump -U user dbname > backup_\$(date +%Y%m%d_%H%M%S).sql"
        echo "2. Verify backup size is reasonable"
        echo "3. Re-run after backup confirmation"
        exit 2
    fi
fi

exit 0
```

**Вариант B: безопасная обёртка для миграций**

```bash
# scripts/safe-migrate.sh
#!/bin/bash
set -e

echo "🔍 Pre-migration checks..."

# 1. Check environment
if [[ "$NODE_ENV" == "production" ]]; then
    echo "❌ BLOCKED: Use migration service for production"
    exit 1
fi

# 2. Create backup
BACKUP_FILE="backups/pre-migration-$(date +%Y%m%d_%H%M%S).sql"
mkdir -p backups
pg_dump $DATABASE_URL > "$BACKUP_FILE"
echo "✅ Backup created: $BACKUP_FILE"

# 3. Run migration
echo "🚀 Running migration..."
npm run prisma:migrate:dev

# 4. Verify
echo "🔍 Verifying database state..."
npm run prisma:validate

echo "✅ Migration complete. Backup: $BACKUP_FILE"
```

**Вариант C: протокол в CLAUDE.md**

```markdown
## Database Operations

### Destructive Operations Protocol

**NEVER run these without backup**:
- DELETE, DROP, TRUNCATE, ALTER...DROP

**Required steps**:
1. Announce in #dev-ops Slack channel
2. Create backup: `./scripts/backup-db.sh`
3. Verify backup: `ls -lh backups/` (should be >0 bytes)
4. Execute in staging FIRST
5. Wait 24h for issues
6. Execute in production with on-call engineer present

**Emergency rollback**:
```bash
psql $DATABASE_URL < backups/[latest].sql
```
```

### MCP database safety

If using MCP database servers (Postgres, MySQL, etc.): **Warning (checked 2026-11-30):** npm marks `@modelcontextprotocol/server-postgres`, used in the example below, as deprecated: "Archived and unmaintained; no security guarantees" ([servers-archived](https://github.com/modelcontextprotocol/servers-archived)). Read the `postgres` entry as an illustration of the configuration format, and do not run that package against real data.

```json
{
  "mcpServers": {
    "database": {
      "command": "npx",
      "args": ["@modelcontextprotocol/server-postgres"],
      "env": {
        "POSTGRES_URL": "postgres://readonly:***@dev-db.example.com:5432/appdb"
      },
      "comment": "READ-ONLY user for safety"
    }
  }
}
```

**Важно**: для MCP используйте пользователей базы данных только для чтения. См. [Руководство по конфиденциальности данных](./data-privacy.md#risk-2-mcp-database-access).

---

## Правило 3: завершённость функций

### Проблема

Когда контекста остаётся мало, Claude Code иногда «доделывает» функции наполовину:
- вместо исправления ошибок удаляет существующую функциональность
- для ключевых функций оставляет комментарии `TODO`
- не обрабатывает состояния ошибок
- создаёт фиктивные реализации

**Реальные случаи**:
- проверка платежей «исправлена» полным удалением проверки
- обработка ошибок «добавлена» через `throw new Error("Not implemented")`
- функция «завершена» с `// TODO: Add actual logic here`

### Правило

**Никогда не выкатывайте реализованные наполовину функции. Если начал — доводи до рабочего состояния.**

### Реализация

**Вариант A: ограничение в CLAUDE.md**

```markdown
## Feature Implementation Standards

### NON-NEGOTIABLE

1. **No TODOs for core functionality**
   - TODOs allowed ONLY for future enhancements
   - Core features must be complete and working

2. **No mock implementations**
   - No `throw new Error("Not implemented")`
   - No fake data generators in production code paths

3. **Complete error handling**
   - Every async call has try/catch
   - Every user input is validated
   - Every API call has timeout and retry logic

4. **Downgrade = Delete the feature entirely**
   - If you can't fix properly, remove the feature
   - Document why in commit message
   - Create issue for proper implementation

### Validation

Before accepting changes, verify:
- [ ] No `TODO` in modified files (except future enhancements)
- [ ] No `throw new Error("Not implemented")`
- [ ] No commented-out code without explanation
- [ ] All new functions have error handling
```

**Вариант B: git-хук pre-commit**

```bash
# .git/hooks/pre-commit
#!/bin/bash

# Check staged files for "half-assing" patterns
STAGED=$(git diff --cached --name-only --diff-filter=ACM)

for FILE in $STAGED; do
    if [[ "$FILE" =~ \.(ts|tsx|js|jsx|py)$ ]]; then
        # Check for TODOs in core logic (not tests)
        if ! [[ "$FILE" =~ test|spec ]]; then
            if git diff --cached "$FILE" | grep -E "^\+.*TODO.*implement|^\+.*Not implemented"; then
                echo "❌ COMMIT BLOCKED: TODO/Not implemented in $FILE"
                echo "   Complete the feature or remove it entirely."
                exit 1
            fi
        fi

        # Check for mock placeholders
        if git diff --cached "$FILE" | grep -E "^\+.*(MOCK_DATA|fakeData|placeholder)"; then
            echo "⚠️ WARNING: Mock data detected in $FILE"
            echo "   Ensure this is intentional for staging/dev only."
        fi
    fi
done

exit 0
```

**Вариант C: команда-оценщик результата**

```bash
# Before committing
/validate-changes

# This runs the output-evaluator agent (see examples/agents/output-evaluator.md)
# which scores changes on:
# - Correctness (10/10)
# - Completeness (10/10)  ← Detects half-assing
# - Safety (10/10)
```

---

## Правило 4: блокировка инфраструктуры

### Проблема

Claude может менять конфигурации инфраструктуры, не понимая последствий для production:
- меняет тома в Docker Compose → потеря данных
- правит `.env.example` → ломает онбординг
- обновляет Terraform → непреднамеренное изменение ресурсов
- подправляет манифесты Kubernetes → простой

### Правило

**Изменения инфраструктуры требуют явного разрешения команды.**

Файлы под защитой:
- `docker-compose.yml`, `Dockerfile`
- `.env.example` (шаблоны, а НЕ личный .env.local)
- `kubernetes/`, `k8s/`, `terraform/`, `helm/`
- конфигурации CI/CD (`.github/workflows/`, `.gitlab-ci.yml`)
- схемы базы данных (требуется ревью миграций)

### Реализация

**Вариант A: запрет разрешения**

```json
{
  "permissions": {
    "deny": [
      "Edit(docker-compose.yml)",
      "Edit(Dockerfile)",
      "Edit(.env.example)",
      "Edit(terraform/**)",
      "Edit(kubernetes/**)",
      "Edit(.github/workflows/**)",
      "Edit(prisma/schema.prisma)"
    ]
  }
}
```

**Вариант B: правило в CLAUDE.md**

```markdown
## Infrastructure Changes

You are **FORBIDDEN** from modifying these without explicit permission:

- `docker-compose.yml`, `Dockerfile`
- `.env.example` (template for new developers)
- `terraform/`, `kubernetes/` (infrastructure as code)
- `.github/workflows/` (CI/CD pipelines)
- `prisma/schema.prisma` (database schema)

**If infrastructure change is needed**:
1. Ask user: "This requires infrastructure change. Should I create an RFC?"
2. Create RFC document in `docs/rfcs/YYYYMMDD-<title>.md`
3. Do NOT modify files until RFC approved
```

**Примечание**: личные файлы `.env.local` менять можно (они перечислены в gitignore).

---

## Правило 5: безопасность зависимостей

### Проблема

Добавление зависимостей без одобрения команды:
- увеличивает размер сборки (производительность)
- вносит уязвимости безопасности
- создаёт проблемы с лицензионным соответствием
- добавляет нагрузку на сопровождение

**Реальные случаи**:
- добавили `moment.js` (200 КБ), хотя в проекте уже был `date-fns` (крошечный)
- установили `lodash`, когда проект использует `ramda`
- добавили библиотеку под GPL → нарушение лицензии для проприетарной кодовой базы

Ворота одобрения зависимостей работают только тогда, когда кто-то действительно разбирает, что тянет за собой новый пакет. [Разбор триажа цепочки поставок на реальной скомпрометированной зависимости](https://www.florian.bruniaux.com/guides/claude-code-attack-surface/) показывает, как это выглядит на практике.

### Правило

**Никаких новых зависимостей без явного одобрения.**

### Реализация

**Вариант A: запрет разрешений для менеджеров пакетов**

```json
{
  "permissions": {
    "deny": [
      "Bash(npm install *)",
      "Bash(npm i *)",
      "Bash(pnpm add *)",
      "Bash(yarn add *)",
      "Bash(pip install *)",
      "Bash(poetry add *)"
    ],
    "allow": [
      "Bash(npm install)",
      "Bash(pnpm install)",
      "Bash(pip install -r requirements.txt)"
    ]
  }
}
```

**Вариант B: протокол в CLAUDE.md**

```markdown
## Dependency Management

### Immutable Stack Rule

**You are FORBIDDEN from adding new dependencies** (`npm install <package>`).

**If new dependency is needed**:
1. Check if existing dependency solves it:
   - Date manipulation? Use existing `date-fns`
   - HTTP requests? Use existing `axios`
   - State management? Use existing `zustand`
2. If genuinely needed, ASK:
   - "I need [package] for [reason]. Existing alternatives: [X, Y]. Should I add it?"
3. Wait for explicit approval
4. User will run: `npm install <package>` manually

**Allowed without asking**:
- `npm install` (installs existing package.json deps)
- Dev dependencies for testing (`-D` flag after approval)
```

**Вариант C: pre-tool хук**

```bash
# .claude/hooks/PreToolUse.sh
if [[ "$TOOL" == "Bash" ]]; then
    COMMAND=$(echo "$INPUT" | jq -r '.tool_input.command')

    # Block dependency installation
    if [[ "$COMMAND" =~ (npm|pnpm|yarn)[[:space:]]+(install|add|i)[[:space:]]+[a-zA-Z] ]]; then
        echo "🚨 BLOCKED: New dependency installation"
        echo ""
        echo "Dependencies must be approved by team lead."
        echo "Create PR with RFC explaining:"
        echo "1. Why this dependency is needed"
        echo "2. Alternatives considered"
        echo "3. Bundle size impact"
        echo "4. License compatibility"
        exit 2
    fi

    # Allow: npm install (no args), npm install -g, pnpm install
    if [[ "$COMMAND" =~ ^(npm|pnpm|yarn)[[:space:]]+install$ ]]; then
        exit 0
    fi
fi
```

---

## Правило 6: следование паттернам

### Проблема

Claude вносит паттерны, несовместимые с кодовой базой:
- использует `class`-компоненты, когда проект на функциональном React
- импортирует `lodash`, когда проект использует `ramda`
- пишет REST-эндпоинты, когда проект на GraphQL
- использует `fetch`, когда проект стандартизирован на `axios`

### Правило

**Придерживайтесь соглашений, уже принятых в кодовой базе. Сначала проверьте, потом реализуйте.**

### Реализация

**Вариант A: соглашения в CLAUDE.md**

```markdown
## Code Conventions

### Tech Stack (DO NOT DEVIATE)

**Frontend**:
- React 18 with **function components + hooks** (NO class components)
- State: Zustand (NOT Redux, Context)
- HTTP: axios (NOT fetch)
- Styling: Tailwind CSS (NOT styled-components, emotion)
- Forms: React Hook Form + Zod

**Backend**:
- Node.js + Express
- Database: Prisma ORM (NOT raw SQL, TypeORM)
- Auth: JWT via jose library
- Validation: Zod schemas

**Testing**:
- Unit: Vitest (NOT Jest)
- E2E: Playwright (NOT Cypress)

### Import Patterns

**Always use**:
```typescript
import { useState } from 'react'           // ✅ Named imports
import axios from 'axios'                  // ✅ Default import
```

**Никогда не используйте**:
```typescript
import React from 'react'                  // ❌ Deprecated pattern
import * as axios from 'axios'             // ❌ Namespace import
```

### Структура файлов

```
src/
  features/          ← Group by feature (NOT by type)
    auth/
      components/
      hooks/
      api/
  shared/            ← Shared utilities
    components/
    hooks/
```

### Дизайн-система

Изменения UI обязаны использовать существующую дизайн-систему:
- проверяйте `src/shared/components/` на предмет существующих компонентов
- используйте утилитарные классы Tailwind из `tailwind.config.js`
- цвета — ТОЛЬКО из палитры `colors.ts`
- типографика — из `typography.config.js`

**Перед созданием нового компонента**:
1. Поиск: `rg "Button" src/shared/components/`
2. Если существует — используйте его
3. Если не существует — спросите: «Создать новый компонент Button или использовать существующую примитивную?»
```

**Option B: Pre-implementation analysis**

```markdown
## Before Implementing

**ALWAYS** run these checks:

1. **Pattern check**:
```bash
# How does codebase handle X?
rg "import.*useState" src/  # Check React patterns
rg "axios\." src/           # Check HTTP patterns
rg "prisma\." src/          # Check DB patterns
```

2. **Существующие компоненты**:
```bash
# Does component already exist?
find src/shared/components -name "*Button*"
find src/shared/components -name "*Modal*"
```

3. **При сомнениях спросите пользователя**:
   - «Вижу, в проекте используется [X]. Следовать этому паттерну или использовать [Y]?»
```

**Option C: Automated validation**

```bash
# .claude/hooks/PostToolUse.sh
#!/bin/bash
if [[ "$TOOL" == "Write" ]] || [[ "$TOOL" == "Edit" ]]; then
    FILE=$(echo "$INPUT" | jq -r '.tool_input.file_path')

    # Check for pattern violations
    if [[ "$FILE" =~ \.(tsx?)$ ]]; then
        CONTENT=$(cat "$FILE")

        # Violation: class components in React
        if echo "$CONTENT" | grep -q "class.*extends.*Component"; then
            echo "⚠️ WARNING: Class component detected in $FILE"
            echo "   Project uses function components. Consider refactoring."
        fi

        # Violation: wrong HTTP library
        if echo "$CONTENT" | grep -q "import.*fetch\|window.fetch"; then
            echo "⚠️ WARNING: fetch() detected in $FILE"
            echo "   Project uses axios. Use: import axios from 'axios'"
        fi
    fi
fi
```

---

## Правило 7: парадокс верификации

### В чём проблема

Когда ИИ справляется в 99% случаев, привычная человеческая проверка становится хрупкой:

**Парадокс**: чем выше надёжность ИИ, тем ниже качество человеческой рецензии.

- **Усталость бдительности**: редкие ошибки (1%) проскакивают, потому что люди бессознательно доверяют паттернам, которые обычно работают
- **Слепое доверие паттерну**: ручная рецензия деградирует, когда рецензенты перестают ждать ошибок
- **Ложная уверенность**: «последние 50 раз сработало» создаёт слепые зоны для 51-го сбоя
- **Когнитивная нагрузка**: люди не приспособлены стабильно ловить ошибки, встречающиеся раз на сто

**Реальные инциденты**:
- Проверка платежей обошла валидацию после 200 успешных транзакций → мошенничество на транзакции №201
- Проверка безопасности пропущена, потому что «ИИ всегда правильно делает аутентификацию» → утечка учётных данных
- Набор тестов проходит в 99% случаев → баг в production из того 1% случаев, которые не тестировались

**Источник**: [Alan Engineering Team (Charles Gorintin, Maxime Le Bras), февраль 2026](https://www.linkedin.com/pulse/le-principe-de-la-tour-eiffel-et-ralph-wiggum-maxime-le-bras-psmxe/)

### Правило

**Стройте автоматизированные системы безопасности вместо того, чтобы полагаться на человеческую бдительность.**

Как только надёжность ИИ превышает ~95%, переходите от ручной рецензии к автоматическим ограничителям.

### Антипаттерны и лучшие подходы

| Антипаттерн | Лучший подход |
|--------------|-----------------|
| Ручная рецензия каждого вывода ИИ | Автоматизированные наборы тестов + выборочная рецензия |
| Доверие потому, что «в прошлый раз сработало» | Контракты верификации (тесты, типы, линты) |
| Человек как единственный обнаружитель ошибок | Ограничители с быстым отказом (гейты CI/CD) |
| Стратегия «выборочной проверки» для частых операций с ИИ | Всеобъемлющая автоматизированная валидация |
| Усталость рецензента = падение планки со временем | Непреложные автоматизированные планки качества |

### Реализация

**Вариант A: стек автоматических ограничителей**

```yaml
# .github/workflows/ai-safety.yml
name: AI Output Validation

on: [pull_request]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - name: Type safety
        run: npm run typecheck      # Catch type errors AI missed

      - name: Lint rules
        run: npm run lint            # Enforce code standards

      - name: Unit tests
        run: npm run test            # Verify behavior contracts

      - name: E2E tests
        run: npm run test:e2e        # Catch integration failures

      - name: Security audit
        run: npm audit               # Detect vulnerable dependencies

      - name: Bundle analysis
        run: npm run analyze         # Catch bloat/regressions

      # Human review ONLY after all automation passes
```

**Вариант B: контракты верификации в CLAUDE.md**

```markdown
## Verification Protocol

### NEVER rely on human review alone

**Automated verification required**:
1. **Type safety**: `npm run typecheck` must pass (zero errors)
2. **Tests**: `npm run test` coverage ≥ 80% for new code
3. **Lint**: `npm run lint` must pass (zero warnings)
4. **Security**: `npm audit` must show zero high/critical vulnerabilities
5. **Performance**: Lighthouse score ≥ 90 for affected pages

**Human review is for**:
- Architecture decisions
- UX/design choices
- Business logic validation
- Edge cases automation can't catch

**Human review is NOT for**:
- Syntax errors (use linters)
- Type errors (use TypeScript)
- Performance regressions (use benchmarks)
- Security issues (use automated scanners)
```

**Вариант C: чек-лист перед слиянием (автоматический)**

```bash
# .claude/hooks/PreCommit.sh
#!/bin/bash

echo "🔍 Running automated verification (Verification Paradox defense)..."

# 1. Type safety
npm run typecheck || { echo "❌ Type errors detected"; exit 1; }

# 2. Lint
npm run lint || { echo "❌ Lint errors detected"; exit 1; }

# 3. Tests
npm run test || { echo "❌ Tests failing"; exit 1; }

# 4. Security
npm audit --audit-level=high || { echo "❌ Security vulnerabilities detected"; exit 1; }

echo "✅ All automated checks passed"
echo "💡 Human review can now focus on architecture/UX/business logic"
```

### Крайние случаи

| Сценарий | Поведение |
|----------|----------|
| ИИ пишет идеальный код в 99,9% случаев | ВСЁ РАВНО запускайте автоматизацию (парадокс действует даже при 99,9%) |
| Цейтнот, «просто выкатывай» | Автоматизация не обсуждается (быстро ≠ пропустить безопасность) |
| Тривиальные правки (исправление опечатки) | Запускайте автоматизацию (опечатки ломают production) |
| Экстренный хотфикс | Автоматизация ОБЯЗАТЕЛЬНА (стресс = выше доля ошибок) |

### Почему это важно

**Старая модель (до ИИ)**:
- Качество кода = человеческая экспертиза + тщательная рецензия
- Ошибки ловят опытные разработчики
- Качество рецензии остаётся стабильным

**Новая модель (с помощью ИИ)**:
- ИИ выдаёт качественный код в 95%+ случаев
- Люди становятся самодовольными («ИИ обычно справляется»)
- 5% ошибок проскакивают через утомлённую рецензию

**Решение**: автоматизируйте рутинную верификацию (синтаксис, типы, тесты), а человеческое внимание оставьте для творческой и стратегической рецензии.

### Связь с другими правилами

- **Правило 3 (полнота функциональности)**: автоматические тесты проверяют, что функциональность действительно завершена
- **Правило 2 (безопасность базы данных)**: тесты миграций ловят разрушительные операции
- **Правило 6 (следование паттернам)**: линтеры автоматически навязывают соглашения проекта

Сторонним отражением этого парадокса со стороны агента является паттерн «разрыв верификации», описанный в [рабочем процессе TDD](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/workflows/tdd-with-claude.md#the-verification-gap).

---

## Интеграция с существующими рабочими процессами

### С план-режимом

```bash
# Before multi-file changes
/plan

# Claude enters read-only mode, explores codebase
# Identifies patterns, conventions, existing implementations
# Proposes plan following project conventions
# You review before execution
```

### С хуками git

Эти правила интегрируются в существующие рабочие процессы git:

```bash
# .git/hooks/pre-commit
#!/bin/bash

# Run safety checks
./.claude/hooks/production-safety-check.sh

# If blocked, commit fails
exit $?
```

### С CI/CD

Добавьте шаг валидации:

```yaml
# .github/workflows/pr-validation.yml
name: PR Validation
on: [pull_request]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # full history so `git diff origin/main...HEAD` works

      - name: Check for half-assing
        run: |
          if git diff origin/main...HEAD | grep -E "TODO.*implement|Not implemented"; then
            echo "❌ PR contains incomplete features"
            exit 1
          fi

      - name: Check for unauthorized deps
        run: |
          git diff origin/main...HEAD -- package.json | grep -E '^\+.*"[^"]+": "[^"]+"' || exit 0
          echo "⚠️ New dependencies detected. Review required."
```

---

## Устранение неполадок

### «Эти правила слишком ограничительны»

**Решение**: адаптируйте под размер вашей команды и стадию проекта.

| Размер команды | Рекомендуемые правила |
|-----------|-------------------|
| 1–2 разработчика | Только правила 1, 3, 6 |
| 3–10 разработчиков | Правила 1, 3, 5, 6 |
| 10+ разработчиков или production | Все 6 правил |

### «Claude постоянно блокируется»

**Решение**: правила работают! Варианты:

1. **Выдать временное разрешение**:
   ```bash
   # In CLAUDE.md
   ## Temporary Override (expires 2026-01-25)
   For this feature only: infrastructure changes allowed.
   Reason: Setting up new microservice.
   ```

2. **Создать исключение**:
   ```json
   {
     "permissions": {
       "allow": ["Edit(docker-compose.dev.yml)"],
       "deny": ["Edit(docker-compose.prod.yml)"]
     }
   }
   ```

3. **Проверить, уместно ли правило**:
   - Разработчик в одиночку блокирует сам себя? → Удалите правило
   - Команде нужна гибкость? → Используйте "ask" вместо "deny"

### «Как навязать правила всей команде?»

**Решение**: коммитьте в репозиторий, а не в личный конфиг.

```bash
# Shared team rules
/project/.claude/settings.json        # Committed
/project/CLAUDE.md                    # Committed

# Personal overrides
/project/.claude/settings.local.json  # Gitignored
/project/.claude/CLAUDE.md            # Gitignored
```

Командные настройки имеют приоритет, но отдельные участники могут добровольно взять более строгие правила.

---

## См. также

- [Паттерны проектирования с ИИ: Saga](../core/ai-design-patterns.md#saga): контрольные точки не отменяют shell-команды и удалённые эффекты, поэтому для каждого внешнего эффекта нужна записанная компенсация
- [Ultimate Guide §9.12 Лучшие практики Git](../ultimate-guide.md#912-git-best-practices--workflows): рабочий процесс коммитов, паттерн Plan → Act
- [Руководство по усилению безопасности](./security-hardening.md): безопасность MCP, защита секретов, стек хуков
- [Руководство по конфиденциальности данных](./data-privacy.md): риски MCP для баз данных, политики хранения
- [Корпоративное управление ИИ](./enterprise-governance.md): управление на уровне организации, хартии использования, рабочий процесс approvals MCP, уровни ограничителей, соответствие требованиям
- [Подходы к внедрению](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/roles/adoption-approaches.md): настройка команды, общие соглашения, развёртывание в корпоративной среде
- [План-режим](#23-plan-mode): безопасное исследование перед исполнением
- [Система разрешений](../ultimate-guide.md#33-settings--permissions): правила разрешения/запрета, хуки

---

## Краткая справка

### Строгость правил

| Правило | Строгость | К чему приводит нарушение |
|------|----------|----------------------|
| 1. Стабильность портов | 🔴 Критично | Простой команды, сбои развёртывания |
| 2. Безопасность базы данных | 🔴 Критично | Потеря данных, влияние на клиентов |
| 3. Полнота функциональности | 🟡 Высокая | Баги в production, технический долг |
| 4. Блокировка инфраструктуры | 🟠 Высокая | Простой, проблемы безопасности |
| 5. Безопасность зависимостей | 🟡 Средняя | Разрастание бандла, проблемы лицензий |
| 6. Следование паттернам | 🟢 Низкая | Непоследовательность кода, нагрузка на сопровождение |

### Способы принуждения

| Способ | Строгость | Время настройки | Для чего лучше |
|--------|------------|------------|----------|
| **Запрет разрешений (deny)** | 100% (блокирует) | 2 мин | Критичные правила (1, 2, 4) |
| **Хуки перед вызовом инструмента** | 100% (блокирует) | 10 мин | Пользовательская логика, специфику команды |
| **Правила в CLAUDE.md** | ~70% (Claude их соблюдает) | 5 мин | Соглашения, руководящие указания |
| **Предупреждения после вызова инструмента** | ~30% (только предупреждает) | 5 мин | Лучшие практики, предложения |
| **Хуки git** | 100% (блокирует коммиты) | 15 мин | Последняя страховка перед push |

### Распространённые паттерны

**Разрешить изменения в staging, заблокировать production**:
```json
{
  "permissions": {
    "allow": ["Edit(docker-compose.dev.yml)"],
    "deny": ["Edit(docker-compose.prod.yml)"]
  }
}
```

**Требовать подтверждения для чувствительных операций**:
```json
{
  "permissions": {
    "ask": ["Bash(rm -rf *)", "Bash(DROP TABLE *)"]
  }
}
```

**Временный обход со сроком действия**:
```markdown
## Temporary Override (expires 2026-02-01)
Infrastructure changes allowed for migration project.
After expiry: revert to standard rules.
```

---

## Правило 6: безопасность автономного цикла

### Проблема

У автономных циклов агента (сессия Claude работает без присмотра часами, обрабатывает очередь, следит за системой) есть режим отказа, который трудно отладить: процесс *выглядит* работающим, но незаметно завис. Ошибки нет. Код выхода нет. Просто ничего не происходит — при этом расходуется ваш бюджет API.

Это случается, когда:
- Claude попадает в цикл рассуждений без условия выхода
- Вызов инструмента зависает, ожидая ресурс, которого уже нет
- Сессия натыкается на пограничный случай, который не даёт ни вывода, ни сбоя

### Правило

Для любой автономной сессии, которая должна работать дольше нескольких минут, реализуйте механизм «сердцебиения» (heartbeat). Если сердцебиение прекратилось, убейте всю **группу процессов**, а не только родительский процесс.

**Почему группа процессов, а не только родитель**: Claude Code порождает дочерние процессы (команды оболочки, вызовы инструментов). Если убить только родителя, осиротевшие дочерние процессы продолжат потреблять ресурсы и потенциально совершать действия без присмотра.

### Реализация

**Записчик сердцебиения** работает внутри автономного цикла как хук PostToolUse:

```bash
#!/bin/bash
# .claude/hooks/autonomous-heartbeat.sh
# PostToolUse hook: write timestamp after every tool use

HEARTBEAT_FILE="${CLAUDE_HEARTBEAT_FILE:-/tmp/claude-heartbeat-$$}"
date +%s > "$HEARTBEAT_FILE"
```

**Watchdog «мёртвец»** (dead-man watchdog) работает отдельным процессом рядом с Claude:

```bash
#!/bin/bash
# scripts/watchdog.sh
# Usage: ./scripts/watchdog.sh <timeout_seconds> <pid>

TIMEOUT="${1:-30}"
TARGET_PID="${2:-}"
HEARTBEAT_FILE="${CLAUDE_HEARTBEAT_FILE:-/tmp/claude-heartbeat-$TARGET_PID}"

if [[ -z "$TARGET_PID" ]]; then
  echo "Usage: watchdog.sh <timeout_seconds> <pid>" >&2
  exit 1
fi

while true; do
  sleep 5

  if ! kill -0 "$TARGET_PID" 2>/dev/null; then
    echo "Watchdog: process $TARGET_PID has exited cleanly"
    exit 0
  fi

  if [[ -f "$HEARTBEAT_FILE" ]]; then
    LAST_BEAT=$(cat "$HEARTBEAT_FILE")
    NOW=$(date +%s)
    AGE=$(( NOW - LAST_BEAT ))

    if [[ "$AGE" -gt "$TIMEOUT" ]]; then
      echo "Watchdog: no heartbeat for ${AGE}s (limit: ${TIMEOUT}s) — killing process group"
      kill -TERM -"$TARGET_PID" 2>/dev/null || kill -TERM "$TARGET_PID"
      sleep 2
      kill -KILL -"$TARGET_PID" 2>/dev/null || true
      rm -f "$HEARTBEAT_FILE"
      exit 1
    fi
  fi
done
```

**Скрипт запуска**, который связывает их вместе:

```bash
#!/bin/bash
export CLAUDE_HEARTBEAT_FILE="/tmp/claude-heartbeat-$$"

claude --print "Process the task queue in tasks.json" &
CLAUDE_PID=$!

./scripts/watchdog.sh 30 "$CLAUDE_PID" &
WATCHDOG_PID=$!

wait "$CLAUDE_PID"
EXIT_CODE=$?

kill "$WATCHDOG_PID" 2>/dev/null
rm -f "$CLAUDE_HEARTBEAT_FILE"
exit "$EXIT_CODE"
```

### Настройка тайм-аута

| Тип задачи | Рекомендуемый тайм-аут |
|-----------|-------------------|
| Простые файловые операции | 15–30 с |
| Веб-запросы, вызовы API | 60 с |
| Компиляция кода, запуск тестов | 120 с |
| Долгие исследовательские задачи | 300 с |

Начните с 30 с и увеличивайте только тогда, когда заметите обоснованные паузы длиннее вашего тайм-аута.

### Когда это НЕ применять

- Интерактивные сессии (вы наблюдаете за процессом): watchdog не даёт никакой пользы
- Задачи короче 5 минут: накладные расходы на настройку не оправданы
- Конвейеры, где сбои ожидаемы и обработаны логикой повторов

> **Благодарность**: Паттерн «сердцебиение + переключатель мёртвеца» для автономных агентов взят из [Everything Claude Code Security Guide](https://github.com/affaan-m/everything-claude-code) (Affaan Mustafa). Убийство группы процессов и отделение watchdog — их вклад.

---

**Version**: 1.0.0
**Last Updated**: 2026-01-21
**Changelog**: Initial version based on community-validated production patterns
