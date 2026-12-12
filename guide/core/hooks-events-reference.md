---
title: "Claude Code Hooks Events Reference: All 34 Events, Matchers & Schemas"
description: "Complete reference for all 34 Claude Code hook events: matcher fields, input schemas, decision control, and timeout defaults, with copy-paste JSON examples for each event."
tags: [reference, hooks]
---

> 🇷🇺 Неофициальный перевод на русский. Оригинал: [guide/core/hooks-events-reference.md](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/core/hooks-events-reference.md) — Florian Bruniaux, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.ru). Перевод машинный (Qwen) с выборочной вычиткой; при расхождении верен оригинал.


# Справочник по событиям хуков

Полный справочник по всем 34 событиям хуков Claude Code: поля матчера, схемы входных данных, управление решениями и значения тайм-аутов по умолчанию. Источник — официальная документация Anthropic ([справочник по хукам](https://code.claude.com/docs/en/hooks)), сверенный с Claude Code v2.1.284. Событие `PreSkillShellCommand`, добавленное в v2.1.332, проверено 01.12.2026.

Скилл аудита находится в `examples/skills/eval-hooks/SKILL.md`.

См. также: [Автоматизация агентов на основе событий](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/workflows/event-driven-agents.md) — о построении рабочих процессов на хуках, и [Укрепление безопасности: стартовые хуки](../security/security-hardening.md#16-startup-hooks-code-execution-before-your-first-prompt) — о рисках выполнения кода через хуки.

---

## Быстрый справочник

| Событие | Когда срабатывает | Поле матчера | Может блокировать? | Тайм-аут по умолчанию |
|-------|-----------|---------------|------------|----------------|
| `SessionStart` | Сессия начинается или возобновляется | `source` | Нет | 600 c |
| `Setup` | `--init-only` или `-p --init/--maintenance` | `trigger` | Нет | 600 c |
| `UserPromptSubmit` | Пользователь отправляет промпт | отсутствует | Да | **30 c** |
| `UserPromptExpansion` | Слэш-команда разворачивается в промпт | `command_name` | Да | 600 c |
| `PreSkillShellCommand` | Перед выполнением внедрённой shell-команды скилла или команды (v2.1.332+) | `tool_name` (`Bash`, `PowerShell`) | Да (только блокировка) | 600 c |
| `PreToolUse` | Перед выполнением вызова инструмента | `tool_name` | Да | 600 c |
| `PermissionRequest` | Вызову инструмента нужно решение о разрешении | `tool_name` | Не через exit 2; только объект `decision` в JSON | 600 c |
| `PermissionDenied` | Классификатор автоматического режима отклоняет вызов | `tool_name` | Нет (только повторная попытка) | 600 c |
| `PostToolUse` | После успешного вызова инструмента | `tool_name` | Нет (stderr передаётся Claude) | 600 c |
| `PostToolUseFailure` | После неудачного вызова инструмента | `tool_name` | Нет | 600 c |
| `PostToolBatch` | После завершения всего параллельного пакета | отсутствует | Да (останавливает цикл) | 600 c |
| `Notification` | Claude отправляет уведомление | `notification_type` | Нет | 600 c |
| `MessageDisplay` | Текст сообщения ассистента передаётся потоково | отсутствует | Нет | **10 c** |
| `SubagentStart` | Под-агент запущен через инструмент Agent | `agent_type` | Нет | 600 c |
| `SubagentStop` | Под-агент завершил работу | `agent_type` | Да | 600 c |
| `TaskCreated` | Задача создаётся через TaskCreate | отсутствует | Да | 600 c |
| `TaskCompleted` | Задача помечается как выполненная | отсутствует | Да | 600 c |
| `Stop` | Claude завершает ответ | отсутствует | Да (продолжает ход) | 600 c |
| `StopFailure` | Ход завершается из-за ошибки API | `error` | Нет (игнорируется) | 600 c |
| `TeammateIdle` | Участник команды агентов переходит в режим ожидания | отсутствует | Да | 600 c |
| `InstructionsLoaded` | Загружен файл CLAUDE.md или файл правил | `load_reason` | Нет | 600 c |
| `ConfigChange` | Файл настроек меняется во время сессии | `source` | Да (кроме `policy_settings`) | 600 c |
| `CwdChanged` | Рабочий каталог меняется | отсутствует | Нет | 600 c |
| `DirectoryAdded` | Каталог добавлен через `/add-dir` или SDK-функцию `register_repo_root` | `source` | Нет | 600 c |
| `FileChanged` | Отслеживаемый файл меняется на диске | имя файла (точное совпадение) | Нет | 600 c |
| `WorktreeCreate` | Создаётся worktree | отсутствует | Да (любой ненулевой код) | 600 c |
| `WorktreeRemove` | Worktree удаляется | отсутствует | Да (любой ненулевой код приводит к ошибке удаления, если каталог остаётся на месте) | 600 c |
| `PreCompact` | Перед сжатием контекста (compaction) | `trigger` | Да | 600 c |
| `PostCompact` | После завершения сжатия контекста | `trigger` | Нет | 600 c |
| `PreModelSwitch` | Перед применением запрошенного переключения модели | каноническое целевое имя модели | Да | **30 c** |
| `PostModelSwitch` | После смены модели в сессии, включая автоматические смены | каноническое целевое имя модели | Нет | **30 c** |
| `Elicitation` | MCP-сервер запрашивает ввод пользователя | `mcp_server_name` | Да | 600 c |
| `ElicitationResult` | Пользователь отвечает на запрос MCP | `mcp_server_name` | Да | 600 c |
| `SessionEnd` | Сессия завершается | `reason` | Нет | **бюджет 1,5 c** |

**Исключения тайм-аутов**: значение по умолчанию 600 c для хуков типов `command`, `http` и `mcp_tool` снижается до 30 c для событий `UserPromptSubmit`, `PreModelSwitch` и `PostModelSwitch` и до 10 c для `MessageDisplay`. Для хуков типа `prompt` по умолчанию действует 30 c, для хуков типа `agent` — 60 c. Для `SessionEnd` установлен общий бюджет в 1,5 c; собственный параметр `timeout` у отдельного хука повышает его до наибольшего заданного значения, но не более 60 c. Тайм-ауты хуков из плагинов бюджет не повышают. Превышение тайм-аута у хука `command`, `http` или `mcp_tool` на событии `PreToolUse` не блокирует вызов инструмента, а на `PreModelSwitch` — блокирует переключение.

---

## Значения матчера по событиям

Поле `matcher` фильтрует по разным полям в зависимости от типа события.

### События инструментов: матчер фильтрует по `tool_name`

События: `PreToolUse`, `PostToolUse`, `PostToolUseFailure`, `PermissionRequest`, `PermissionDenied`, `PreSkillShellCommand` (только `Bash` или `PowerShell`)

Значения: `Bash`, `Edit`, `Write`, `Read`, `Glob`, `Grep`, `Agent`, `WebFetch`, `WebSearch`, `AskUserQuestion`, `ExitPlanMode`, а также инструменты MCP в виде `mcp__<server>__<tool>`.

Правила совпадения (для всех событий с поддержкой матчера):
- Состоят только из букв, цифр, `_`, `-`, пробелов, `,` и `|`: точная строка либо список точных строк, разделённых `|` или `,` (`Edit|Write`, `Edit, Write`). Дефисы в множестве точных строк требуют версии v2.1.195 или новее.
- Содержат любой другой символ: регулярное выражение JavaScript без привязки к краям (`mcp__memory__.*`). `Edit.*` совпадёт и с `NotebookEdit`; для точного совпадения всей строки привяжите его через `^...$`.
- `"*"`, `""` или отсутствие матчера: совпадает со всеми.
- Для `FileChanged` и `StopFailure` используется более узкое множество точных совпадений (только буквы, цифры, `_`, `|`); дефис, пробел или запятая оставляют матчер на пути регулярного выражения.

Чтобы сматчить все инструменты с одного MCP-сервера, используйте `mcp__memory__.*` (символы `.*` обязательны: `mcp__memory` без них — это точная строка, и она не совпадёт ни с одним инструментом).

### SessionStart: матчер фильтрует по `source`

| Значение | Когда |
|-------|------|
| `startup` | Новая сессия |
| `resume` | `--resume`, `--continue` или `/resume` |
| `clear` | `/clear` |
| `compact` | Автоматическое или ручное сжатие контекста |
| `fork` | Форкнутая сессия |

### Setup: матчер фильтрует по `trigger`

| Значение | Когда |
|-------|------|
| `init` | `claude --init-only` или `claude -p --init` |
| `maintenance` | `claude -p --maintenance` |

### SessionEnd: матчер фильтрует по `reason`

| Значение | Когда |
|-------|------|
| `clear` | Команда `/clear` |
| `resume` | Интерактивное переключение через `/resume` |
| `logout` | Пользователь вышел из системы |
| `prompt_input_exit` | Выход при видимом поле ввода промпта |
| `other` | Другие причины выхода |

Значение `bypass_permissions_disabled` удалено в v2.1.234; уберите его из матчеров `SessionEnd`.

### Notification: матчер фильтрует по `notification_type`

Значения: `permission_prompt`, `idle_prompt`, `auth_success`, `elicitation_dialog`, `elicitation_url_dialog`, `elicitation_complete`, `elicitation_response`, `agent_needs_input`, `agent_completed`, `quota_auto_resume_fired`, `quota_auto_resume_stale`, `quota_auto_resume_disabled`

### SubagentStart / SubagentStop: matcher фильтрует по `agent_type`

Значения: `general-purpose`, `Explore`, `Plan` или имена пользовательских агентов (поле `name` из frontmatter агента, а не имя файла).

### PreCompact / PostCompact: matcher фильтрует по `trigger`

Значения: `manual` (из `/compact`), `auto` (автоматически)

### InstructionsLoaded: matcher фильтрует по `load_reason`

Значения: `session_start`, `nested_traversal`, `path_glob_match`, `include`, `compact`

### ConfigChange: matcher фильтрует по `source`

Значения: `user_settings`, `project_settings`, `local_settings`, `policy_settings`, `skills`

### StopFailure: matcher фильтрует по `error`

Значения: `rate_limit`, `overloaded`, `authentication_failed`, `oauth_org_not_allowed`, `account_on_hold`, `billing_error`, `invalid_request`, `model_not_found`, `server_error`, `max_output_tokens`, `cloud_credential_error` (v2.1.267+), `unknown`

### UserPromptExpansion: matcher фильтрует по `command_name`

Имя вашего скилла или команды так, как его ввёл пользователь (без ведущего `/`).

### Elicitation / ElicitationResult: matcher фильтрует по `mcp_server_name`

Имя настроенного вами MCP-сервера.

### DirectoryAdded: matcher фильтрует по `source`

Значения: `slash_command` (`/add-dir`), `register_repo_root` (управляющий запрос SDK)

### PreModelSwitch / PostModelSwitch: matcher фильтрует по каноническому целевому имени модели

Matcher сравнивается с каноническим именем, полученным из `to_model`, без учёта суффикса `[1m]`: `claude-opus-5`, `claude-opus-4-6|claude-opus-5`, `.*opus.*`. Когда Claude Code не может вывести каноническое имя (например, пользовательский идентификатор, доступный только через шлюз), выполняются все хуки PreModelSwitch независимо от matcher, поэтому блокирующему хуку стоит также проверять `to_model`.

### FileChanged: matcher = буквальные имена файлов

Значение разбивается по `|`, каждый сегмент регистрируется как буквальное имя файла, за которым ведётся наблюдение в текущем каталоге. Пример: `".envrc|.env"`. В отличие от других событий, регулярные выражения здесь не применяются. Одно и то же значение и формирует список наблюдения, и фильтрует, какие хуки запускаются.

### События без поддержки matcher

`UserPromptSubmit`, `PostToolBatch`, `Stop`, `TeammateIdle`, `TaskCreated`, `TaskCompleted`, `WorktreeCreate`, `WorktreeRemove`, `CwdChanged`, `MessageDisplay`

Поле `matcher`, добавленное к этим событиям, молча игнорируется.

---

## Поведение кода выхода 2 для каждого события

Код выхода 2 — единственный код, который блокирует действие сам по себе. Claude Code читает поля JSON-вывода из stdout при любом коде выхода, а не только при 0: для событий, использующих стандартную модель решений, корректное JSON-решение (например, `permissionDecision: "deny"` или `decision: "block"`) вступает в силу при коде 0 или любом другом коде, отличном от 2, а код 2 блокирует действие даже если JSON говорит `allow`. Код выхода 1 без корректного JSON — неблокирующая ошибка: действие выполняется, а первая строка stderr появляется в расшифровке. `WorktreeCreate` и `WorktreeRemove` — исключения: любой ненулевой код приводит их к сбою.

| Событие | Что происходит при коде выхода 2 |
|-------|------------------------|
| `PreToolUse` | Блокирует вызов инструмента; stderr передаётся Claude |
| `PreSkillShellCommand` | Блокирует внедряемую команду; скилл загружается без своего вывода |
| `PermissionRequest` | Не учитывается: процедура разрешения продолжается без изменений, а stderr отбрасывается. Запрещайте через объект JSON `decision` |
| `UserPromptSubmit` | Блокирует промпт и стирает его из контекста |
| `UserPromptExpansion` | Блокирует раскрытие |
| `Stop` | Не даёт остановиться; ход продолжается |
| `SubagentStop` | Не даёт под-агенту остановиться |
| `TeammateIdle` | Напарник продолжает работу; stderr возвращается ему |
| `TaskCreated` | Откатывает создание задачи; stderr возвращается |
| `TaskCompleted` | Не даёт завершить; stderr возвращается |
| `ConfigChange` | Блокирует изменение конфигурации (кроме `policy_settings`) |
| `PostToolBatch` | Останавливает агентный цикл перед следующим вызовом модели |
| `PreCompact` | Блокирует сжатие контекста |
| `Elicitation` | Отклоняет запрос уточнения |
| `ElicitationResult` | Блокирует ответ (фактическое действие становится отказом) |
| `WorktreeCreate` | **Любой** ненулевой код выхода приводит создание к сбою |
| `WorktreeRemove` | **Любой** ненулевой код выхода приводит удаление к сбою, если каталог всё ещё существует после него |
| `PreModelSwitch` | Блокирует переключение модели и показывает stderr пользователю |
| `PostModelSwitch` | Показывает stderr только пользователю; модель уже переключена |
| `PostToolUse` | Показывает stderr Claude (инструмент уже выполнен) |
| `PostToolUseFailure` | Показывает stderr Claude |
| `StopFailure` | Полностью игнорируется (вывод и код выхода игнорируются) |
| `SessionEnd` | Показывает stderr только пользователю |
| `SessionStart`, `Setup`, `SubagentStart` | Показывает stderr только пользователю |
| `Notification` | Показывает stderr только пользователю |
| `InstructionsLoaded` | Код выхода игнорируется |
| `PermissionDenied` | Код выхода и stderr игнорируются |
| `CwdChanged`, `FileChanged` | Показывает stderr только пользователю |
| `DirectoryAdded` | stderr попадает в журнал отладки; каталог уже добавлен |
| `PostCompact` | Показывает stderr только пользователю |
| `MessageDisplay` | Исходный текст отображается без изменений |

---

## Формат управления решением для каждого события

### Поле верхнего уровня `decision`

Используется: `UserPromptSubmit`, `UserPromptExpansion`, `PostToolUse`, `PostToolUseFailure`, `PostToolBatch`, `Stop`, `SubagentStop`, `ConfigChange`, `PreCompact`

```json
{ "decision": "block", "reason": "Explanation" }
```

Допустимо только `"block"`. Чтобы разрешить, опустите `decision`. Для `Stop` и `SubagentStop` `reason` становится следующей инструкцией для Claude.

### PreToolUse

Использует `hookSpecificOutput` для более гибкого управления. Приоритет при конфликте хуков: `deny > defer > ask > allow`.

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "allow | deny | ask | defer",
    "permissionDecisionReason": "Shown to user (allow/ask) or to Claude (deny)",
    "updatedInput": { "field": "new value" },
    "additionalContext": "Context injected next to tool result"
  }
}
```

`defer` работает только в режиме `-p` (неинтерактивном). Процесс завершается с `stop_reason: "tool_deferred"`, и вызывающий процесс может позже возобновить работу. `defer` не работает, когда Claude выполняет несколько вызовов инструментов одновременно.

### PreSkillShellCommand

Требуется Claude Code v2.1.332 или новее. [Хуки `PreToolUse` не срабатывают для внедряемых команд](https://code.claude.com/docs/en/hooks#preskillshellcommand) (строки `` !`<command>` `` lines and ` ```! `, которые выполняет скилл или команда во время загрузки), поэтому зарегистрируйте скрипт на обоих событиях, чтобы охватить и их, и обычные вызовы инструментов.

- Хук выполняется после [проверки разрешений для внедряемых команд](https://code.claude.com/docs/en/skills#permission-checks-on-injected-commands), в том числе в режиме `bypassPermissions`. Он умеет только блокировать: exit 2, `permissionDecision: "deny"` или верхнеуровневый `decision: "block"`. `ask`, `defer` и любой `updatedInput` тоже блокируют. `continue: false` приводит к сбою вызова скилла.
- Для хука, который должен блокировать, используйте матчер `Bash|PowerShell`, не-async обработчик `command`, `http` или `mcp_tool` и `onFailure: "block"`. Хук типа `prompt` или `agent` здесь выполниться не может и блокирует каждую подходящую команду.
- Определите его в файле настроек или в плагине. Внедряемые команды скилла при первой загрузке в сессии и при загрузке внутри под-агента выполняются без хуков из его собственного frontmatter; внедряемые команды форкнутого скилла выполняются без хуков его собственного frontmatter и без хуков его под-агента.
- В более ранних версиях внедряемые команды выполняются без вызова хука, а согласно changelog, в v2.1.331 и старше файл настроек, упоминающий это событие, открывает диалог при запуске. [`requiredMinimumVersion`](https://code.claude.com/docs/en/settings-reference#requiredminimumversion) задаёт минимально допустимую версию.

### PreModelSwitch

Exit-код 2 или верхнеуровневый `decision: "block"` отменяют переключение. Для более тонкого управления используйте `hookSpecificOutput.permissionDecision` со значениями `allow`, `deny` или `ask` (без `defer`, `updatedInput` и `additionalContext`).

### TaskCreated

Exit-код 2 или верхнеуровневый `decision: "block"` отменяют создание задачи. `continue: false` игнорируется.

### PermissionRequest

Хук, завершившийся с exit 2 без объекта `decision`, оставляет ход проверки разрешений без изменений. Только объект `decision` разрешает или запрещает. Хуки типа `agent` на этом событии пропускаются. В сессиях, где нельзя показать запрос (например, фоновые под-агенты в режиме `-p`), эти хуки всё равно выполняются, и вызов отклоняется, если ни один хук ничего не решил.

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PermissionRequest",
    "decision": {
      "behavior": "allow | deny",
      "updatedInput": {},
      "updatedPermissions": [],
      "message": "Reason for deny",
      "interrupt": false
    }
  }
}
```

### PermissionDenied

Exit-код и stderr игнорируются. Чтобы сигнализировать о повторной попытке:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PermissionDenied",
    "retry": true
  }
}
```

`retry: true` не отменяет отказ. Начиная с v2.1.331 он сообщает Claude, что нужно снова выполнить отклонённый вызов, только если именно вы этот вызов и запросили ([changelog](https://code.claude.com/docs/en/changelog)). Claude Code игнорирует его, если классификатор не вынес вердикт.

### PostToolUse

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PostToolUse",
    "additionalContext": "Context injected next to tool result",
    "updatedToolOutput": { "stdout": "...", "stderr": "", "interrupted": false, "isImage": false }
  }
}
```

`updatedToolOutput` меняет то, что видит Claude, а не то, что уже выполнилось. Он должен в точности соответствовать форме вывода инструмента. Для встроенных инструментов с некорректной формой выполняется откат к исходному выводу.

### WorktreeCreate

Command-хуки выводят абсолютный путь в stdout. HTTP-хуки возвращают:

```json
{ "hookSpecificOutput": { "hookEventName": "WorktreeCreate", "worktreePath": "/abs/path" } }
```

Любая ошибка или отсутствующий путь приводят к сбою создания worktree.

### MessageDisplay

```json
{
  "hookSpecificOutput": {
    "hookEventName": "MessageDisplay",
    "displayContent": "Replacement text shown on screen"
  }
}
```

Меняет только то, что появляется на экране. Claude и транскрипт сохраняют оригинал.

### SessionStart (дополнительные поля)

```json
{
  "hookSpecificOutput": {
    "hookEventName": "SessionStart",
    "additionalContext": "Context before first prompt",
    "sessionTitle": "branch-or-feature-name",
    "watchPaths": ["/absolute/path/to/watch"],
    "reloadSkills": true,
    "initialUserMessage": "First turn in -p mode"
  }
}
```

`reloadSkills: true` заставляет заново просканировать каталоги скиллов после завершения хуков, так что скиллы, установленные хуком, сразу становятся доступны в той же сессии.

### Elicitation

```json
{
  "hookSpecificOutput": {
    "hookEventName": "Elicitation",
    "action": "accept | decline | cancel",
    "content": { "field_name": "value" }
  }
}
```

### ElicitationResult

Тот же формат, что и у вывода Elicitation. Переопределяет то, что отправил пользователь.

### Универсальные поля (все события)

```json
{
  "continue": false,
  "stopReason": "Message shown to user (not Claude)",
  "suppressOutput": true,
  "systemMessage": "Warning shown to user",
  "terminalSequence": "\033]777;notify;Title;Body\007"
}
```

`continue: false` полностью останавливает Claude и имеет приоритет над всеми полями решения.

`terminalSequence`: desktop-уведомления и заголовки окон через последовательности OSC. Разрешены только OSC `0/1/2/9/99/777` и BEL. Прямая запись в `/dev/tty` начиная с v2.1.139 завершается ошибкой, потому что хуки выполняются без управляющего терминала.

---

## Ключевые входные поля для каждого события

Все события получают: `session_id`, `transcript_path`, `cwd`, `hook_event_name` и обычно `permission_mode`. Хуки под-агентов также получают `agent_id` и `agent_type`.

| Событие | Дополнительные входные поля, специфичные для события |
|-------|----------------------------------|
| `SessionStart` | `source`, `model`, необязательно `agent_type`, `session_title` |
| `Setup` | `trigger` (`"init"` или `"maintenance"`) |
| `UserPromptSubmit` | `prompt` |
| `UserPromptExpansion` | `expansion_type`, `command_name`, `command_args`, `command_source`, `prompt` |
| `PreSkillShellCommand` | `tool_name`, `tool_input.command`, `tool_use_id`, `command_name`, `command_source`, `invoked_by` |
| `PreToolUse` | `tool_name`, `tool_input`, `tool_use_id` |
| `PermissionRequest` | `tool_name`, `tool_input`, `permission_suggestions` |
| `PermissionDenied` | `tool_name`, `tool_input`, `tool_use_id`, `reason` |
| `PostToolUse` | `tool_name`, `tool_input`, `tool_response`, `tool_use_id`, `duration_ms` |
| `PostToolUseFailure` | `tool_name`, `tool_input`, `tool_use_id`, `error`, `is_interrupt`, `duration_ms` |
| `PostToolBatch` | `tool_calls` (массив с `tool_name`, `tool_input`, `tool_use_id`, `tool_response`) |
| `Notification` | `message`, `title`, `notification_type` |
| `MessageDisplay` | `turn_id`, `message_id`, `index`, `final`, `delta` |
| `SubagentStart` | `agent_id`, `agent_type` |
| `SubagentStop` | `stop_hook_active`, `agent_id`, `agent_type`, `agent_transcript_path`, `last_assistant_message` |
| `TaskCreated` | `task_id`, `task_subject`, `task_description`, `teammate_name`, `team_name` |
| `TaskCompleted` | `task_id`, `task_subject`, `task_description`, `teammate_name`, `team_name` |
| `Stop` | `stop_hook_active`, `last_assistant_message`, `background_tasks`, `session_crons` |
| `StopFailure` | `error`, `error_details`, `last_assistant_message` |
| `TeammateIdle` | `teammate_name`, `team_name` |
| `InstructionsLoaded` | `file_path`, `memory_type`, `load_reason`, `globs`, `trigger_file_path`, `parent_file_path` |
| `ConfigChange` | `source`, `file_path` |
| `CwdChanged` | `old_cwd`, `new_cwd` |
| `DirectoryAdded` | `directory`, `source` |
| `FileChanged` | `file_path`, `event` (`"change"`, `"add"`, `"unlink"`) |
| `WorktreeCreate` | `name` (slug для нового worktree) |
| `WorktreeRemove` | `worktree_path` |
| `PreCompact` | `trigger`, `custom_instructions` |
| `PostCompact` | `trigger`, `compact_summary` |
| `PreModelSwitch` | `from_model`, `to_model`, `requested_model`, `source`, `context_tokens`, `prompt_cache_warm`, `cache_ttl`, `estimated_cache_write_usd`, `pricing` |
| `PostModelSwitch` | То же, что у `PreModelSwitch`; у `source` добавляются `auto` и `resume` |
| `Elicitation` | `mcp_server_name`, `message`, `mode`, `url`, `elicitation_id`, `requested_schema` |
| `ElicitationResult` | `mcp_server_name`, `action`, `mode`, `elicitation_id`, `content` |
| `SessionEnd` | `reason` |

---

## Поля обработчика хука

### Общие поля (все типы)

| Поле | Описание |
|-------|-------------|
| `type` | `command`, `http`, `mcp_tool`, `prompt` или `agent` |
| `if` | Синтаксис правил разрешений для сужения обработчика. Вычисляется только для `PreToolUse`, `PostToolUse`, `PostToolUseFailure`, `PermissionRequest`, `PermissionDenied` и `PreSkillShellCommand`. При любом другом событии хук с заданным `if` никогда не выполняется |
| `onFailure` | `"continue"` или `"block"` для хуков `command`, `http` и `mcp_tool`. `"block"` останавливает действие, если хук завершился ошибкой или по таймауту; требуется v2.1.295+ (v2.1.328+ для `mcp_tool`). [Справка](https://code.claude.com/docs/en/hooks#block-the-action-when-a-hook-fails) |
| `timeout` | Секунды до отмены. Не действует на уже запущенный хук `command` с `async: true`; по-прежнему действует вместе с `asyncRewake` |
| `statusMessage` | Пользовательское сообщение индикатора выполнения пока работает хук |
| `once` | Выполнить один раз за сессию, затем удалить. Учитывается только в frontmatter скилла, в файлах настроек игнорируется |

### Поля хука `command`

| Поле | Описание |
|-------|-------------|
| `command` | Команда оболочки или путь к исполняемому файлу |
| `args` | Вектор аргументов: включает форму exec (без участия оболочки) |
| `async` | `true`, чтобы выполнять в фоне без блокировки |
| `asyncRewake` | Как `async: true`, но будит Claude при завершении с кодом 2, показывая stderr (или stdout, если stderr пуст) как системное напоминание |
| `shell` | `"bash"` (по умолчанию) или `"powershell"` (Windows) |

**Форма оболочки** (`args` отсутствует): `command` передаётся в `sh -c`. Поддерживает конвейеры, `&&`, шаблоны имён файлов.
**Форма exec** (`args` присутствует): `command` — это исполняемый файл, каждый элемент `args` подаётся дословно как один аргумент. Используйте для путей с пробелами или когда ссылаетесь на `${CLAUDE_PROJECT_DIR}`.

### Поля HTTP-хука

| Поле | Описание |
|-------|-------------|
| `url` | URL конечной точки POST |
| `headers` | Дополнительные заголовки (поддерживается подстановка `$VAR`) |
| `allowedEnvVars` | Переменные окружения, которым разрешена подстановка в значения заголовков |

Ответы с кодом, отличным от 2xx, не блокируют выполнение. Чтобы заблокировать, верните 2xx с `decision: "block"` в теле JSON.

### Поля хука MCP-инструмента

| Поле | Описание |
|-------|-------------|
| `server` | Имя подключённого MCP-сервера |
| `tool` | Имя инструмента на этом сервере |
| `input` | Аргументы инструмента. Строковые значения поддерживают подстановку `${path}` из входных данных хука |

Сервер уже должен быть подключён. `SessionStart` и `Setup` обычно срабатывают раньше, чем серверы успевают подключиться.

### Поля хука `prompt`

| Поле | Описание |
|-------|-------------|
| `prompt` | Текст промпта. Используйте `$ARGUMENTS` для JSON-входа хука |
| `model` | Переопределение модели (по умолчанию: быстрая модель, обычно Haiku) |
| `continueOnBlock` | При `ok: false` передать причину обратно Claude и продолжить вместо остановки |

Возвращает `{ "ok": true/false, "reason": "..." }`. Список событий, принимающих хуки `prompt`, см. в разделе [Поддержка типов хуков по событиям](#hook-type-support-per-event).

### Поля хука `agent`

| Поле | Описание |
|-------|-------------|
| `prompt` | Описание задачи. Используйте `$ARGUMENTS` для JSON-входа хука |
| `model` | Переопределение модели |

Запускает под-агента, который может использовать Read, Grep, Glob (до 50 ходов), а затем возвращает ту же схему `{ "ok": true/false }`. Экспериментальная функция.

<a id="hook-type-support-per-event"></a>

### Поддержка типов хуков по событиям

| Группа событий | Поддерживаемые типы обработчиков |
|-------------|-------------------------|
| `PermissionDenied`, `PostToolBatch`, `PostToolUse`, `PostToolUseFailure`, `PreToolUse`, `Stop`, `SubagentStop`, `TaskCompleted`, `TaskCreated`, `TeammateIdle`, `UserPromptExpansion`, `UserPromptSubmit` | `command`, `http`, `mcp_tool`, `prompt`, `agent` |
| `PermissionRequest` | `command`, `http`, `mcp_tool`, `prompt` (хук `agent` пропускается) |
| `ConfigChange`, `CwdChanged`, `DirectoryAdded`, `Elicitation`, `ElicitationResult`, `FileChanged`, `InstructionsLoaded`, `MessageDisplay`, `Notification`, `PostCompact`, `PostModelSwitch`, `PreCompact`, `PreModelSwitch`, `PreSkillShellCommand`, `SessionEnd`, `StopFailure`, `SubagentStart`, `WorktreeCreate`, `WorktreeRemove` | `command`, `http`, `mcp_tool` |
| `SessionStart`, `Setup` | `command`, `mcp_tool` |

При `PermissionDenied` хуки `prompt` и `agent` выполняются, но их вывод отбрасывается.

---

## Подстановочные пути

| Подстановка | Разрешается в |
|-------------|-------------|
| `${CLAUDE_PROJECT_DIR}` | Корневой каталог проекта |
| `${CLAUDE_PLUGIN_ROOT}` | Каталог установки плагина (меняется при обновлении) |
| `${CLAUDE_PLUGIN_DATA}` | Каталог постоянных данных плагина (сохраняется между обновлениями) |

Для хуков, ссылающихся на эти подстановки, предпочитайте форму exec: каждый элемент `args` передаётся дословно, кавычки для пробелов и специальных символов не нужны.

---

## CLAUDE_ENV_FILE

Доступен в хуках `SessionStart`, `Setup`, `CwdChanged` и `FileChanged`. Записывайте в этот путь строки `export VAR=value`, чтобы сохранить переменные для последующих команд Bash в сессии.

```bash
if [ -n "$CLAUDE_ENV_FILE" ]; then
  echo 'export NODE_ENV=production' >> "$CLAUDE_ENV_FILE"
fi
```

Используйте дописывание (`>>`), чтобы сохранить переменные, заданные другими хуками.

---

## Распространённые подводные камни

**Лимит продолжений хука Stop**: и `decision: "block"`, и `additionalContext` проходят через вход `stop_hook_active` и через лимит в 8 продолжений подряд. Читайте `stop_hook_active` из stdin и завершайтесь с кодом 0, когда он равен `true`, чтобы Claude мог корректно остановиться.

**Exit 1 не блокирует выполнение**: без корректного JSON-вывода только exit 2 блокирует вызов PreToolUse или UserPromptSubmit. Exit 1 ничего не блокирует: действие выполняется. Хук также может блокировать выполнение кодом 0 с JSON-решением вроде `permissionDecision: "deny"`. Несуществующий путь к скрипту завершается ошибкой с кодом наподобие 127, который тоже ничего не блокирует, — так опечатка в пути молча отключает защитный фильтр политики.

**asyncRewake против async**: `asyncRewake: true` запускает хук в фоне И будит сессию, когда процесс завершается с кодом 2, даже если Claude бездействует. Используйте, когда длительная фоновая проверка должна сообщить о сбое прямо посреди сессии.

**Бюджет SessionEnd**: общий бюджет — 1,5 с. Параметр `timeout: 30` у хука повышает бюджет до 30 с (максимум 60 с), но хук без собственного `timeout` сохраняет default 1,5 с. Таймауты хуков плагинов бюджет не повышают. `CLAUDE_CODE_SESSIONEND_HOOKS_TIMEOUT_MS=5000` переопределяет бюджет и, начиная с v2.1.268, задаёт ещё и таймаут хуков без собственного.

**Пакетная отправка MessageDisplay**: в интерактивном режиме срабатывает несколько раз на сообщение (по разу на пакет строк), а в режимах `-p`/Agent SDK — один раз после всего сообщения. `final: true` помечает последний пакет; не полагайтесь на непустой `delta` как на сигнал конца.

**WorktreeCreate полностью заменяет git**: хук должен сам выполнить всю настройку worktree. Файл `.worktreeinclude` не обрабатывается. Копируйте `.env` и прочие локальные файлы внутри хука.

**Поле if у событий, не связанных с инструментами**: если добавить `if` к `SessionStart`, `Stop` или любому событию без инструмента, хук просто перестанет запускаться.

**Несколько хуков PreToolUse с updatedInput**: все подходящие хуки выполняются параллельно. Конфликтующие решения разрешаются в порядке `deny > defer > ask > allow`, но в документации не определено, чей `updatedInput` побеждает, когда несколько хуков переписывают один и тот же вызов. Не оставляйте двух хуков на одном matcher, которые оба возвращают `updatedInput`.

**PermissionRequest не блокируется через exit 2**: используйте `hookSpecificOutput.decision.behavior: "deny"` в JSON-выводе. Для этого события exit 2 не действует, а хуки `agent` с v2.1.280 на нём пропускаются.

**Дублирующиеся обработчики**: один и тот же обработчик, определённый в нескольких файлах настроек, выполняется один раз. Копия того же обработчика из плагина или скилла остаётся отдельной.

**Prompt-хуки на PermissionDenied**: вывод отбрасывается. Единственное поле, которое это событие читает, — `hookSpecificOutput.retry`, а хуки prompt и agent задать его не могут. Для сигналов повторной попытки используйте command-хук.

**Хуки без управляющего терминала**: с v2.1.139 хуки работают без `/dev/tty`. Вместо записи escape-последовательностей напрямую выдавайте уведомления рабочего стола и заголовки окон через `terminalSequence` в JSON-выводе.

**Таймаут UserPromptSubmit по умолчанию**: 30 с, а не 600 с. Зависший хук здесь блокирует весь пользовательский ввод. Задайте явный `timeout`, если нужно больше времени.

**Хуки как паттерны проектирования**: [AI Design Patterns](./ai-design-patterns.md#observer) сопоставляет хуки с паттернами Observer, Decorator, Command и Deterministic gate и указывает, где каждая аналогия даёт сбой.
