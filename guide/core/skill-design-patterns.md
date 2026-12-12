---
title: "Skill Design Patterns"
description: "Architectural patterns for designing robust, token-efficient Claude Code skills with multi-agent pipelines"
tags: [skills, architecture, multi-agent, patterns, design]
---

> 🇷🇺 Неофициальный перевод на русский. Оригинал: [guide/core/skill-design-patterns.md](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/core/skill-design-patterns.md) — Florian Bruniaux, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.ru). Перевод машинный (Qwen) с выборочной вычиткой; при расхождении верен оригинал.


# Паттерны проектирования скиллов

> **Смежные**: [Методологии разработки](./methodologies.md) | [Координация нескольких агентов](../ultimate-guide.md#920-agent-teams-multi-agent-coordination)

Практические паттерны для скиллов, выходящих за рамки одного агента и одного промпта в одном файле. Эти паттерны рассчитаны на конкретные сбои: под-агенты, заново обнаруживающие одни и те же факты; правила, применяемые не к тем файлам; скиллы, в которых обнаружение смешано с устранением.

---

## Передача общего эталона

**Проблема**: когда вы запускаете N параллельных под-агентов для аудита или анализа набора артефактов, каждый агент самостоятельно выясняет одни и те же базовые факты (список файлов, структуру навигации, команды CLI, схему). Это N избыточных чтений, N независимых фактов, которым нужно доверять, и N шансов, что один из агентов увидит устаревшее состояние файла.

**Паттерн**: оркестратор один раз вычисляет общие исходные факты, а затем дословно вставляет один и тот же блок в промпт каждого под-агента.

```
Orchestrator (Phase 1)
  ├── Read nav structure → extract groups
  ├── Glob files → get current list
  ├── List CLI commands → get current commands
  └── Compile into "Ground Truth" string

Orchestrator (Phase 2)
  ├── Agent 1 prompt: "## Ground Truth\n{shared block}\n\n## Your Scope\nSection A"
  ├── Agent 2 prompt: "## Ground Truth\n{shared block}\n\n## Your Scope\nSection B"
  └── Agent 3 prompt: "## Ground Truth\n{shared block}\n\n## Your Scope\nSection C"
```

**Что входит в общий блок**:
- Навигация или иерархия файлов (чтобы каждый агент знал, что существует)
- Актуальные команды CLI или конечные точки API (чтобы ловить ссылки на удалённые команды)
- Список доменных сущностей (пакеты, модули, сервисы)
- Текущая дата (чтобы ловить устаревшие ссылки на версии)

**Почему это работает**: каждый агент начинает с одного и того же снимка. Агент не может выдумать команду CLI, которая существует, если в списке эталона показано, что её нет. Оркестратор — единственный источник истины для структуры; под-агенты — единственный источник истины для содержания назначенного им раздела.

**Компромисс по токенам**: общий блок добавляет токены в промпт каждого под-агента. Для параллельного аудита из 5 агентов блок эталона на 500 токенов обходится в 2500 токенов сразу. Устранение повторного выяснения каждым агентом окупает эти затраты, и ещё с избытком. Подгоняйте размер блока под то, что действительно нужно, а не под всё, что можно было бы включить.

**Примечание к реализации**: блок эталона должен быть строкой, а не ссылкой на файл. Если вы укажете агентам «прочитай `docs.json`», каждый агент прочитает его самостоятельно. Соберите его один раз в оркестраторе и вставьте в промпты.

> Наблюдается в [скилле аудита документации Packmind](https://github.com/PackmindHub/packmind) (.claude/skills/doc-audit/SKILL.md, фаза 1). См. [Благодарности](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/core/credits.md).

---

## Предварительно отобранные ссылки через paths во frontmatter

**Проблема**: у вас есть набор файлов с правилами (стандарты кодирования, политики безопасности, руководства по стилю). Каждый из них применяется к определённому подмножеству файлов кодовой базы. Если передать все правила агенту-рецензенту, он применит правила к файлам, для которых те не писались, порождая ложные срабатывания и расходуя контекст впустую.

**Паттерн**: добавьте в каждый файл с правилами поле `paths:` во frontmatter с glob-шаблоном. Перед запуском агентов-рецензентов оркестратор читает этот frontmatter, сопоставляет шаблоны со списком изменённых файлов и передаёт каждому агенту только применимые правила.

```yaml
# .claude/rules/standard-testing-good-practices.md
---
name: Testing Good Practices
paths: "**/*.spec.ts,**/*.test.ts"
alwaysApply: false
description: Testing conventions for TypeScript unit and integration tests
---

## Rules
- Use `describe` blocks for grouping related tests
...
```

Логика оркестратора (простые шаги):

```
1. Glob .claude/rules/**/*.md → list all rule files
2. For each rule file:
   a. Read YAML frontmatter → extract paths (glob pattern)
   b. If alwaysApply: true → include unconditionally
   c. If alwaysApply: false → match paths against modified files list
   d. Include if at least one modified file matches the glob
3. Pass the filtered rule set to each review agent
```

**Главные преимущества**:
- Тестовый файл не проверяется правилами безопасности бекенда
- Файл миграции не проверяется руководствами по стилю фронтенда
- Контекст каждого агента содержит только применимые правила к тому, что он рецензирует

**Масштабирование**: при 50 файлах правил типичный PR, затрагивающий 8 TypeScript spec-файлов, может совпасть с 3 правилами. Без фильтрации агент читает 50 правил. С фильтрацией — 3. Отношение полезного сигнала к шуму для агента улучшается пропорционально.

**Когда добавлять `paths:` во frontmatter**: для любого правила с явной областью типов файлов (тестовые файлы, файлы миграций, компоненты фронтенда, маршруты API). Правила, которые действительно глобальны, используют `alwaysApply: true` и пропускают шаг сопоставления.

> Наблюдается в [скилле qa-review Packmind](https://github.com/PackmindHub/packmind) (.claude/skills/qa-review/SKILL.md, фаза 5). См. [Благодарности](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/core/credits.md).

---

## Область ответственности: только обнаружение

**Проблема**: у скилла, который и обнаруживает проблемы, и исправляет их, два вида отказов: ложные срабатывания (обнаружено и исправлено то, что проблемой не являлось) и неполные исправления (обнаружено верно, а исправлено неверно). Смешение обоих ухудшает и то и другое и лишает пользователя контрольной точки для рецензии.

**Паттерн**: явно ограничьте скилл только обнаружением. Скилл готовит отчёт. Устранение — отдельный шаг, который запускает пользователь, прочитав отчёт.

Укажите это в начале скилла:

```markdown
**This skill only detects issues. It does not fix them.**
```

Затем обеспечивайте это: никаких записей в файлы, никаких правок, никаких git-коммитов внутри скилла. Результат — всегда markdown-отчёт или находки в консоли.

**Когда это правило можно нарушить**: исключение — скиллы, созданные специально для автоматического устранения (скиллы в стиле codemod, скиллы обновления зависимостей). Они должны явно указывать, что вносят изменения, и поддерживать режим пробного прогона.

**Практическая ценность**: скиллы только для обнаружения безопасно запускать в main, в CI и на боевых конфигурациях. Пользователь может вызывать такой скилл, не опасаясь непреднамеренных изменений, благодаря чему их стоит запускать чаще и на большем числе кодовых баз.

> Повторяющийся паттерн в qa-review, playbook-audit и doc-audit в [репозитории Packmind](https://github.com/PackmindHub/packmind) (Apache 2.0). См. [Благодарности](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/core/credits.md).

---

## Диспетчер обработчиков входных данных

**Проблема**: скилл, обрабатывающий два и более разнородных типа входных данных (изображения против текста, задачи GitHub против макетов дизайна), либо обрастает сложной ветвистой логикой в главном файле, либо становится слишком жёстким для разных точек входа.

**Паттерн**: храните по одному файлу-обработчику входных данных на каждый тип во вложенном каталоге `inputs/`. Главный SKILL.md спрашивает пользователя, какой тип применим, а затем загружает соответствующий файл-обработчик.

```
.claude/skills/my-skill/
├── SKILL.md                 # Orchestrator: asks user, dispatches to input handler
└── inputs/
    ├── github-issue.md      # Handler for GitHub issue input
    └── visual-mockup.md     # Handler for screenshot/image input
```

SKILL.md (сокращённо):

```markdown
## Step 1: Identify Input Type

Ask the user: "Are you providing a GitHub issue or a visual mockup?"

- If GitHub issue → follow the instructions in `inputs/github-issue.md`
- If visual mockup → follow the instructions in `inputs/visual-mockup.md`
```

Каждый файл-обработчик содержит полные инструкции разбора для своего типа входных данных, включая извлечение полей, нормализацию формата и проверку. Главный файл остаётся чистым.

**Когда применять**: когда типы входных данных требуют существенно разной логики разбора (а не просто разных имён полей). Если два входных типа различаются менее чем на 5 шагов, обрабатывайте их инлайн. Паттерн окупается, когда каждый обработчик превысил бы 100 строк.

> Наблюдается в [скилле create-em-spec Packmind](https://github.com/PackmindHub/packmind) (.claude/skills/create-em-spec/inputs/). См. [Благодарности](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/core/credits.md).

---

## Версионируемые подкаталоги для привязки к версии инструмента

**Проблема**: скилл оборачивает CLI-инструмент, поведение которого меняется от версии к версии. Скиллу нужно определять, какая версия установлена у пользователя, и соответственно адаптировать свои инструкции.

**Паттерн**: храните по одному подкаталогу на каждую версию инструмента, поместив в каждый инструкции, специфичные для этой версии:

```
.claude/skills/update-playbook/
├── SKILL.md                         # Detects CLI version, dispatches
└── tool-versions/
    ├── v1.21/
    │   └── apply-changes.md         # Instructions for v1.21
    ├── v1.23/
    │   └── apply-changes.md         # Instructions for v1.23 (different API)
    └── v1.24/
        └── apply-changes.md         # Instructions for v1.24 (breaking change)
```

SKILL.md определяет версию во время выполнения:

```markdown
## Step 1: Detect Tool Version

Run: `my-cli --version`

- If output starts with "1.21" → read `tool-versions/v1.21/apply-changes.md`
- If output starts with "1.23" → read `tool-versions/v1.23/apply-changes.md`
- If output starts with "1.24" → read `tool-versions/v1.24/apply-changes.md`
- If version not recognized → stop and tell the user which versions are supported
```

**Антипаттерн, которого стоит избегать**: не создавайте каталог `my-skill-v2/` рядом с исходным `my-skill/`. Версионируйте *содержимое внутри* скилла, а не сам скилл. Два почти одинаковых скилла сложнее поддерживать, а их вызов запутывает.

**Когда применять**: когда у оборачиваемого CLI-инструмента между версиями появляются ломающие изменения и вам нужно одновременно поддерживать несколько версий. Если достаточно поддерживать только последнюю версию, просто обновляйте скилл на месте.

> Встречается в [скилле Packmind update-playbook](https://github.com/PackmindHub/packmind) (.claude/skills/packmind-update-playbook/). См. [Благодарности](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/core/credits.md).

---

## Двухуровневые стандарты

**Проблема**: исчерпывающий стандарт кодирования длинный (1000–5000 слов). Загружать полный стандарт в контекст при каждой проверке файла раздувает расход токенов и размывает внимание.

**Паттерн**: храните краткое резюме (100–300 слов, с glob в поле `paths:` во frontmatter) в `.claude/rules/`. Сам же канонический стандарт целиком держите в отдельном месте, которое Claude может прочитать по требованию.

```
.claude/rules/standard-testing.md          # Summary + paths glob (200 words)
.standards/standard-testing-full.md        # Full canonical standard (2,000 words)
```

Резюме в `.claude/rules/` включает:
- 3–5 предписывающих правил (в повелительном наклонении: «Используйте X», «Не делайте Y»)
- поле `paths:` во frontmatter, чтобы оно загружалось только для подходящих файлов
- ссылку на полный стандарт на случай, когда нужны подробности

Полный канонический стандарт хранится вне `.claude/rules/`, чтобы не загружаться автоматически.

**Когда применять**: в командах с более чем 10 файлами правил либо с файлами правил в среднем длиннее 500 слов. Для более простых конфигураций достаточно одноуровневого подхода.

**Сопровождение**: обновляя канонический стандарт, обновляйте и резюме. Разделение на два уровня создаёт риск дублирования. Снизить его можно, если свести резюме исключительно к правилам в виде маркеров (без прозаического текста) — тогда оно меняется редко.

> Встречается в [конфигурации правил Packmind](https://github.com/PackmindHub/packmind) (.claude/rules/packmind/). См. [Благодарности](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/core/credits.md).

---

## Планы и спецификации как закоммиченные артефакты

**Проблема**: планы, привязанные к сессии (режим `/plan`, файлы в scratchpad), исчезают вместе с ней. В следующей сессии не остаётся ни записи о том, почему было принято то или иное проектное решение, ни перечня рассмотренных вариантов, ни указания, какой шаг реализации завершён последним.

**Паттерн**: коммитьте планы и связанные с ними проектные спецификации прямо в `.claude/` в виде пар markdown-файлов с датой в имени:

```
.claude/
├── plans/
│   └── 2026-03-15-auth-refactor.md        # High-level plan: phases, tasks, commit messages
└── specs/
    └── 2026-03-15-auth-refactor-design.md  # Companion spec: context, alternatives, rationale
```

Файл плана содержит разбивку реализации с явными сообщениями коммита для каждой задачи:

```markdown
# Auth Refactor Plan

## Task 1: Extract token validation middleware
- Move validation logic from controller into `middleware/auth.ts`
- git commit -m "refactor(auth): extract token validation into middleware"

## Task 2: Add refresh token rotation
- Implement rotation logic with 7-day expiry
- git commit -m "feat(auth): add refresh token rotation with 7-day expiry"
```

Файл спецификации фиксирует то, что легло в основу плана: ограничения, отвергнутые альтернативы и рассуждения, которые через полгода по коду уже не восстановишь:

```markdown
# Auth Refactor Design

## Context
Session token storage flagged by legal review (ISO 27001 compliance gap).
Rotation required per new internal security policy v2.3.

## Rejected approaches
- HttpOnly cookie approach: requires cross-domain config changes (deferred)
- Redis session store: ops team not ready to manage another stateful service
```

Оба файла коммитятся вместе и остаются в репозитории бессрочно.

**Чем это лучше планов, живущих только в сессии**: закоммиченные планы можно искать через grep, сравнивать через diff и возобновлять. Новая сессия способна прочитать `.claude/plans/` и понять незавершённую работу, не восстанавливая её из git log. Спецификация сохраняет рассуждения, которые исчезают из памяти, но становятся важны, когда к решению возвращаешься спустя полгода.

**Соглашение об именовании**: `YYYY-MM-DD-<slug>.md` для плана и `YYYY-MM-DD-<slug>-design.md` для сопутствующей спецификации, обе с одинаковой датой и слагом. Так пары остаются визуально связанными в листингах каталога.

**Когда применять**: для задач реализации, растянутых на несколько сессий, где важна преемственность. Для задачи в одну сессию, укладывающейся в один коммит, накладные расходы того не стоят. Ориентир примерно такой: если работа занимает больше одного дня или больше одной сессии Claude — коммитьте план.

> Встречается в соглашении [Packmind .claude/plans/](https://github.com/PackmindHub/packmind) (Apache 2.0). См. [Благодарности](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/core/credits.md).

---

## Протоколирование промптов во время выполнения

**Проблема**: когда вызов ИИ-провайдера завершается по таймауту или падает, точный отправленный промпт уже не восстановить. Если вы строите скилл или конвейер оценки с несколькими агентами, работающими параллельно, вы теряете возможность разобраться, что именно было передано каждому агенту. Флаг `--debug` помогает лишь тогда, когда вы не забыли его передать.

**Паттерн**: записывайте промпт на диск блокирующей операцией ДО вызова провайдера. Используйте постоянный каталог и имя файла с отметкой времени. Никогда не бросайте исключение из вызова протоколирования.

```typescript
// Run BEFORE provider.invoke(), not after
await writeFile(
  `prompts/debug/${evaluatorName}-${timestamp}.md`,
  fullPrompt,
  "utf-8",
);
// Only now call the provider
const response = await provider.invoke(fullPrompt);
```

Три условия делают этот паттерн работоспособным:

1. **Блокирующая запись** (`await`, а не «выстрелил и забыл»): файл оказывается на диске до начала вызова провайдера. Если падение случится во время вызова, промпт сохранится для разбора.
2. **Всегда включено** (не по флагу отладки): накладные расходы — одна запись файла на агента. Выгода в том, что любой неожиданный результат оставляет постоянную запись.
3. **Никогда не бросает исключений**: сбои протоколирования не должны ломать оценки. Оберните запись в try/catch, при неудаче выведите предупреждение и продолжайте работу.

**Соглашение о каталоге**: используйте путь относительно корня проекта (`prompts/debug/` или `claudedocs/debug/`), а не временный каталог. Временные каталоги очищаются, а эти записи должны переживать запуски.

**Расход токенов**: нулевой (дисковое ввод-вывод происходит вне вызова ИИ). Промпт и так уже находится в памяти, вы просто сохраняете его.

**Когда применять**: любой скилл, который вызывает ИИ-провайдера и где промпт собирается динамически (а не просто статическая строка). Польза пропорциональна сложности промпта: если в промпт подмешиваются эталон, инструкции оценщика и содержимое файлов, одна запись перед вызовом — дешёвая страховка.

> Встречается в [PackmindHub/context-evaluator](https://github.com/PackmindHub/context-evaluator) (`src/shared/evaluation/runtime-prompt-logger.ts`, MIT). См. [Благодарности](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/core/credits.md).

---

## Адаптивный выбор режима: единый или параллельный

**Проблема**: у вас есть N файлов для оценки, и нужно решить: отправить все файлы одному агенту (лучше подходит для межфайловых проблем, но расходует больше контекста) или отправить каждый файл собственному параллельному агенту (дешевле и быстрее, но агент слеп к противоречиям между файлами)?

**Паттерн**: оцените суммарное число токенов до выбора стратегии. Если общее количество укладывается в порог, используйте единый режим — один агент видит всё. Если оно превышает порог, переключитесь на независимых параллельных агентов, по одному на файл.

```typescript
const DEFAULT_MAX_UNIFIED_TOKENS = 100_000;

function canUseUnifiedMode(context: MultiFileContext, maxTokens = DEFAULT_MAX_UNIFIED_TOKENS) {
  if (context.totalTokenEstimate > maxTokens) {
    return {
      viable: false,
      reason: `Combined content (~${context.totalTokenEstimate} tokens) exceeds limit (${maxTokens})`,
    };
  }
  return { viable: true };
}
```

Вызывайте это до построения промптов агентов. Это решение определяет всю остальную часть конвейера:

```
estimateTokens(all files)
  ↓
< 100K → runUnifiedEvaluation(allFiles)   // 1 agent, cross-file detection
> 100K → runAllEvaluators(file)           // N agents, per-file, parallel
```

**Почему порог важен**: в едином режиме агент видит противоречия между корневым `CLAUDE.md` и `CLAUDE.md` в подкаталоге. В параллельном режиме каждый агент видит только один файл и не способен обнаружить такие противоречия. Порог сохраняет межфайловое понимание для небольших репозиториев и при этом держится в практических пределах контекста для больших.

**Калибровка порога**: 100K токенов оставляют место для промпта оценщика (обычно 2–5K) и буфера ответа модели. В собственном сценарии применения задавайте порог как `model_context_window - evaluator_prompt_tokens - response_buffer`. `DEFAULT_MAX_UNIFIED_TOKENS = 100_000` в Pac — консервативное значение по умолчанию для большинства современных моделей.

**Оценка токенов**: точный подсчёт не нужен. Грубой оценки (`chars / 4` для большей части текста на английском) достаточно для решения о режиме. Цена иногда ошибиться в оценке на 10% куда ниже, чем цена дополнительной точности.

> Наблюдено в [PackmindHub/context-evaluator](https://github.com/PackmindHub/context-evaluator) (`src/shared/evaluation/runner.ts` `canUseUnifiedMode()`, MIT). См. [Credits](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/core/credits.md).

---

## Поиск скиллов в нескольких каталогах для совместимости между CLI

**Проблема**: над репозиторием работают несколькими AI coding CLI (Claude Code, плюс Codex, Amp или другая обвязка (harness)). Каждый CLI ожидает скиллы или конфигурацию окружения в своём принятом каталоге. Свести всё в один каталог означает, что большинство CLI его никогда не обнаружат; три почти дублирующих каталога на первый взгляд выглядят как беспорядок.

**Паттерн**: держите в корне репозитория бок о бок по одному каталогу скиллов под каждую конвенцию CLI, причём каждый содержит скиллы под свой CLI, а не копии одного и того же содержимого: `.claude/skills/` для Claude Code, `.agents/skills/` для общей или универсальной агентной конвенции, `.skills/` для общепроектного набора, на который можно направить любой CLI, и `.codex/environments/` для конфигурации окружения Codex. Читайте это как сходимость путей обнаружения в репозитории с несколькими CLI, а не как захламлённость: каждый каталог — отдельный реальный путь обнаружения, а не избыточная копия.

```
.claude/skills/      # 3 skills, Claude Code's own convention
.agents/skills/       # shared/generic agent convention
.skills/              # 6 skills: cli-release, effect-atom-optimistic-updates,
                      #   effect-http-testing, effect-use-pattern, graphite,
                      #   warden-security-review
.codex/environments/  # Codex-specific environment config
```

**Смежная конвенция, заслуживающая заимствования отдельно**: выделенный раздел "References" в README проекта, где названы кодовые базы, на которые команда намеренно направляет своего coding agent как на образцы для подражания (система плагинов, адаптер хранилища, общий стиль кода). Это отличается от каталогов скиллов выше: список чтения для агента, а не путь обнаружения, но цель та же — сделать неявное знание в духе «агент и так понимает, что здесь считается хорошим» явным и версионированным, а не племенным.

**Когда применять**: любой репозиторий, над которым работает более одного AI CLI, если CLI не разделяют конвенцию поиска скиллов. Для репозитория с одним CLI достаточно одного каталога, и этот паттерн ничего не добавляет.

> Наблюдено в [UsefulSoftwareCo/executor](https://github.com/UsefulSoftwareCo/executor) (MIT). Полная оценка, включая прочие конвенции agentic engineering этого репозитория: [`docs/resource-evaluations/executor-integration-governance-layer.md`](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/docs/resource-evaluations/executor-integration-governance-layer.md).

---

## См. также

- [Development Methodologies](./methodologies.md): TDD, SDD, BDD, оркестрация нескольких агентов
- [AI Design Patterns](./ai-design-patterns.md): паттерны уровня обвязки (хуки, под-агенты, контрольные точки), сопоставленные с классическими паттернами проектирования
- [§9.20 Agent Teams](../ultimate-guide.md#920-agent-teams-multi-agent-coordination): Agent Teams, включая паттерн Skeptical Reviewer
- [Credits](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/core/credits.md): полная атрибуция внешних источников
- `examples/skills/mcp-integration-reference/`: шаблон паттерна MCP Reference File
