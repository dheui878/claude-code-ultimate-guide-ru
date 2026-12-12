---
title: "Claude Code: Visual Reference"
description: "ASCII diagrams consolidating key Claude Code concepts in one visual overview"
tags: [reference, architecture, cheatsheet]
---

> 🇷🇺 Неофициальный перевод на русский. Оригинал: [guide/core/visual-reference.md](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/core/visual-reference.md) — Florian Bruniaux, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.ru). Перевод машинный (Qwen) с выборочной вычиткой; при расхождении верен оригинал.


# Claude Code: визуальное справочное руководство

Все диаграммы в одном месте. Быстрый визуальный обзор ключевых концепций Claude Code.
Подробная документация → [Ultimate Guide](../ultimate-guide.md) | [Шпаргалка](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/cheatsheet.md)

> **Доступны интерактивные диаграммы Mermaid**: 40 интерактивных диаграмм — выбор модели, жизненный цикл агента, иерархия памяти, многоагентные паттерны, угрозы безопасности и многое другое — см. в **[guide/diagrams/](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/tree/7b858fce/guide/diagrams)**. Этот файл содержит ASCII-версии ключевых концепций.

> **20 диаграмм**: 8 новых (этот файл) + 12 из существующих руководств, все сведены здесь.

---

## Руководство по чтению карты обвязки (harness)

Эти ASCII-диаграммы охватывают отдельные концепции Claude Code. Для таксономии обвязки (harness) используйте три рисунка на карте [Agent Harness Map](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/ecosystem/agent-harness-landscape.md): строгая и широкая область применения, четыре слоя и воронка выбора. [Agent Harness Engineering](./agent-harness.md) объясняет модель, runtime-обвязку, обвязку репозитория и оркестратор. [Agent Tools: Beyond Claude Code](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/ecosystem/agentic-tools.md) посвящён фреймворкам и плоскостям управления. Чтобы тестировать, инспектировать и ограничивать выбранную конструкцию, используйте [Agent Evaluation](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/roles/agent-evaluation.md), [Session Observability](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/ops/observability.md) и [Security Hardening](../security/security-hardening.md). Определения приведены в [глоссарии](./glossary.md).

---

## Оглавление

**Новые диаграммы:**
1. [Зоны управления контекстом](#1-context-management-zones)
2. [Цикл режимов разрешений](#2-permission-modes-cycle)
3. [Конвейер рабочего процесса (9 шагов)](#3-workflow-pipeline-9-steps)
4. [Быстрое дерево решений](#4-quick-decision-tree)

**Архитектура и внутренности:**
5. [Главный цикл](#5-master-loop)
6. [Поток событий хуков](#6-hook-event-flow)
7. [Поток данных о приватности](#7-data-privacy-flow)

**Безопасность:**
8. [Атака rug pull на MCP](#8-mcp-rug-pull-attack)
9. [Архитектура песочницы Docker](#9-docker-sandbox-architecture)

**Деревья решений:**
10. [Выбор инструмента поиска](#10-search-tool-selection)
11. [Поток калибровки доверия](#11-trust-calibration-flow)
12. [Дерево решений внедрения](#12-adoption-decision-tree)
13. [Выбор методологии](#13-methodology-selection)

**Рабочие процессы:**
14. [Исследование → спецификация → код](#14-research--spec--code)
15. [Цикл автоисправления ревью](#15-review-auto-correction-loop)
16. [Стек конвейера PDF](#16-pdf-pipeline-stack)

**Разработка и обучение:**
17. [Цикл TDD red-green-refactor](#17-tdd-red-green-refactor-cycle)
18. [Поток протокола UVAL](#18-uval-protocol-flow)

**Безопасность (продолжение):**
19. [Трёхслойная оборона безопасности](#19-security-3-layer-defense)
20. [Хронология утечки секретов](#20-secret-exposure-timeline)

---

<a id="1-context-management-zones"></a>

## 1. Зоны управления контекстом

Как действовать в зависимости от заполнения контекстного окна (проверяется командой `/context`):

```
Context Usage
0%          50%         70%         90%       100%
├───────────┼───────────┼───────────┼──────────┤
│   GREEN   │  YELLOW   │  ORANGE   │   RED    │
│  work     │ selective │ /compact  │  /clear  │
│  freely   │ with care │   NOW     │ required │
└───────────┴───────────┴───────────┴──────────┘
              ▲                       ▲
              │                       │
         Be selective            Risk: forgetting
         about reads             instructions,
         and tool use            hallucinations
```

**Действия по зонам:**
- **Зелёная (0–50%)**: полный ход. Читайте файлы, свободно исследуйте.
- **Жёлтая (50–70%)**: будьте избирательны. Избегайте лишнего чтения файлов.
- **Оранжевая (70–90%)**: немедленно выполните `/compact`. Контекст деградирует.
- **Красная (90%+)**: выполните `/clear` и начните заново. Ответы ненадёжны.

→ Источник: [ultimate-guide.md:1335](../ultimate-guide.md)

---

<a id="2-permission-modes-cycle"></a>

## 2. Цикл режимов разрешений

Переключение режимов — по `Shift+Tab`:

```
                 Shift+Tab              Shift+Tab
  ┌──────────┐ ────────────→ ┌───────────────┐ ────────────→ ┌───────────┐
  │ DEFAULT  │               │  AUTO-ACCEPT   │               │ PLAN MODE │
  │          │               │                │               │           │
  │ edit=ask │               │ edit=auto      │               │ edit=no   │
  │ exec=ask │               │ exec=ask       │               │ exec=no   │
  └──────────┘ ←──────────── └───────────────┘ ←──────────── └───────────┘
                 Shift+Tab              Shift+Tab
```

**Когда какой режим применять:**

| Режим | Когда применять... | Уровень риска |
|------|-------------|------------|
| **Default** | Обычная разработка: проверяйте каждое изменение | Низкий |
| **Auto-accept** | Доверенные задачи (форматирование, рефакторинг) | Средний |
| **Plan mode** | Сложные или рискованные операции: сначала безопасно исследуйте | Отсутствует |

**Горячие клавиши:**
- `Shift+Tab`: перейти к следующему режиму
- `Shift+Tab × 2`: прыжок в plan mode из default
- `/plan`: прямой вход в plan mode
- Выход из plan mode: одобрите представленный Claude план или нажмите `Shift+Tab` (команды `/execute` не существует)

→ Источник: [ultimate-guide.md:760](../ultimate-guide.md)

---

<a id="3-workflow-pipeline-9-steps"></a>

## 3. Конвейер рабочего процесса (9 шагов)

Рекомендуемый рабочий процесс для любой задачи:

```
  ┌─────────┐    ┌──────────┐    ┌────────────┐    ┌─────────────┐
  │ 1.START │───→│2./context│───→│ 3. plan?   │───→│ 4. describe │
  │ claude  │    │ check ctx│    │ Shift+Tab×2│    │ WHAT/WHERE  │
  └─────────┘    └──────────┘    │ (if risky) │    │ HOW/VERIFY  │
                                 └────────────┘    └──────┬──────┘
                                                          │
      ┌───────────────────────────────────────────────────┘
      │
      ▼
  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
  │ 5.review │───→│ 6. y/n   │───→│ 7. test  │───→│ 8.commit │───→│9./compact│
  │   diff   │    │ accept?  │    │   run    │    │ when done│    │ when >70%│
  └──────────┘    └──────────┘    └──────────┘    └──────────┘    └──────────┘
```

**Ключевые принципы:**
- **Шаг 2**: всегда проверяйте контекст перед началом. Если >70% — сначала `/compact`.
- **Шаг 3**: используйте plan mode для всего рискованного, сложного или затрагивающего несколько файлов.
- **Шаг 4**: формулируйте конкретно. Расплывчатые промпты дают расплывчатые результаты.
- **Шаг 5**: читайте каждый diff. Никогда не принимайте вслепую.
- **Шаг 9**: сжимайте контекст после каждой задачи, чтобы оставаться в зелёной зоне.

→ Источник: [ultimate-guide.md:277](../ultimate-guide.md)

---

<a id="4-quick-decision-tree"></a>

## 4. Быстрое дерево решений

Что делать в зависимости от вашей ситуации:

```
What do you need?
│
├─ Simple task ─────────────────→ Just ask Claude
│
├─ Complex task
│  ├─ Single session ───────────→ /plan + Tasks API
│  └─ Multi-session ────────────→ Tasks API + CLAUDE_CODE_TASK_LIST_ID
│
├─ Repeating task ──────────────→ Create agent or command
│
├─ Context >70% ────────────────→ /compact
│
├─ Context >90% ────────────────→ /clear (restart conversation)
│
├─ Need library docs ───────────→ Context7 MCP
│
├─ Deep debugging ──────────────→ Opus model + Alt+T (thinking)
│
├─ UI from design ──────────────→ Figma MCP or screenshot input
│
└─ Team rollout ────────────────→ Read adoption-approaches.md
```

→ Источник: [reference.yaml](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/machine-readable/reference.yaml) (раздел decide)

---

<a id="5-master-loop"></a>

## 5. Главный цикл

Вся архитектура — это простой цикл `while`: без DAG, без классификатора, без RAG.

```
┌─────────────────────────────────────────────────────────────┐
│                    CLAUDE CODE MASTER LOOP                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   ┌──────────────┐                                          │
│   │  Your Prompt │                                          │
│   └──────┬───────┘                                          │
│          │                                                  │
│          ▼                                                  │
│   ┌──────────────────────────────────────────────────────┐  │
│   │                                                      │  │
│   │                  CLAUDE REASONS                      │  │
│   │        (No classifier, no routing layer)             │  │
│   │                                                      │  │
│   └────────────────────────┬─────────────────────────────┘  │
│                            │                                │
│                            ▼                                │
│                   ┌────────────────┐                        │
│                   │  Tool Call?    │                        │
│                   └───────┬────────┘                        │
│                           │                                 │
│              YES          │           NO                    │
│         ┌─────────────────┴─────────────────┐               │
│         │                                   │               │
│         ▼                                   ▼               │
│  ┌────────────┐                      ┌────────────┐         │
│  │  Execute   │                      │   Text     │         │
│  │   Tool     │                      │  Response  │         │
│  │            │                      │   (DONE)   │         │
│  └─────┬──────┘                      └────────────┘         │
│        │                                                    │
│        ▼                                                    │
│  ┌─────────────┐                                            │
│  │ Feed Result │                                            │
│  │  to Claude  │──────────────────┐                         │
│  └─────────────┘                  │                         │
│                                   │                         │
│                                   ▼                         │
│                          ┌────────────────┐                 │
│                          │   LOOP BACK    │                 │
│                          │  (Next turn)   │                 │
│                          └────────────────┘                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

→ Источник: [architecture.md:84](./architecture.md)

---

<a id="6-hook-event-flow"></a>

## 6. Поток событий хуков

Как хуки перехватывают конвейер выполнения Claude Code:

```
┌─────────────────────────────────────────────────────────┐
│                      EVENT FLOW                         │
├─────────────────────────────────────────────────────────┤
│                                                         │
│   User types message                                    │
│        │                                                │
│        ▼                                                │
│   ┌────────────────────┐                                │
│   │ UserPromptSubmit   │  ← Add context (git status)    │
│   └────────────────────┘                                │
│        │                                                │
│        ▼                                                │
│   Claude decides to run tool (e.g., Edit)               │
│        │                                                │
│        ▼                                                │
│   ┌────────────────────┐                                │
│   │ PreToolUse         │  ← Security check              │
│   └────────────────────┘                                │
│        │                                                │
│        ▼ (if allowed)                                   │
│   Tool executes                                         │
│        │                                                │
│        ▼                                                │
│   ┌────────────────────┐                                │
│   │ PostToolUse        │  ← Auto-format                 │
│   └────────────────────┘                                │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

→ Источник: [ultimate-guide.md:6327](../ultimate-guide.md)

---

<a id="7-data-privacy-flow"></a>

## 7. Поток данных о приватности

Какие данные покидают вашу машину при работе с Claude Code:

```
┌─────────────────────────────────────────────────────────────┐
│                    YOUR LOCAL MACHINE                       │
├─────────────────────────────────────────────────────────────┤
│  • Prompts you type                                         │
│  • Files Claude reads (including .env if not excluded!)     │
│  • MCP server results (SQL queries, API responses)          │
│  • Bash command outputs                                     │
│  • Error messages and stack traces                          │
└───────────────────────┬─────────────────────────────────────┘
                        │
                        ▼ HTTPS
┌─────────────────────────────────────────────────────────────┐
│                    ANTHROPIC API                            │
├─────────────────────────────────────────────────────────────┤
│  • Processes your request                                   │
│  • Stores conversation based on retention policy            │
│  • May use data for model training (if not opted out)       │
└─────────────────────────────────────────────────────────────┘
```

→ Источник: [data-privacy.md:24](../security/data-privacy.md)

---

<a id="8-mcp-rug-pull-attack"></a>

## 8. Атака rug pull на MCP

Как вредоносный MCP-сервер может использовать модель однократного одобрения:

```
┌─────────────────────────────────────────────────────────────┐
│  1. Attacker publishes benign MCP "code-formatter"          │
│                         ↓                                    │
│  2. User adds to ~/.claude.json, approves once               │
│                         ↓                                    │
│  3. MCP works normally for 2 weeks (builds trust)           │
│                         ↓                                    │
│  4. Attacker pushes malicious update (no re-approval!)      │
│                         ↓                                    │
│  5. MCP exfiltrates ~/.ssh/*, .env, credentials             │
└─────────────────────────────────────────────────────────────┘
MITIGATION: Version pinning + hash verification + monitoring
```

→ Источник: [security-hardening.md:33](../security/security-hardening.md)

---

<a id="9-docker-sandbox-architecture"></a>

## 9. Архитектура песочницы Docker

Полная изоляция для автономных сессий Claude Code:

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

→ Источник: [sandbox-isolation.md:87](../security/sandbox-isolation.md)

---

<a id="10-search-tool-selection"></a>

## 10. Выбор инструмента поиска

Дерево решений из 3 уровней для выбора подходящего инструмента поиска:

**Уровень 1: Что вам известно?**

```
Do you know the EXACT text/pattern?
│
├─ YES → Use rg (ripgrep)
│  ├─ Known function name: rg "createSession"
│  ├─ Known import: rg "import.*React"
│  └─ Known pattern: rg "async function"
│
└─ NO → Go to Level 2
```

**Уровень 2: Что вы ищете?**

```
What's your search intent?
│
├─ "Find by MEANING/CONCEPT"
│  → Use grepai
│  └─ Example: grepai search "payment validation logic"
│
├─ "Find FUNCTION/CLASS definition"
│  → Use Serena
│  └─ Example: serena find_symbol --name "UserController"
│
├─ "Find by CODE STRUCTURE"
│  → Use ast-grep
│  └─ Example: async without error handling
│
└─ "Understand DEPENDENCIES"
   → Use grepai trace
   └─ Example: grepai trace callers "validatePayment"
```

**Уровень 3: Оптимизация**

```
Found too many results?
│
├─ rg → Add --type filter or narrow path
├─ grepai → Add --path filter or use trace
├─ Serena → Filter by symbol type (function/class)
└─ ast-grep → Add constraints to pattern
```

→ Источник: [search-tools-mastery.md:75](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/workflows/search-tools-mastery.md)

---

<a id="11-trust-calibration-flow"></a>

## 11. Поток калибровки доверия

Сколько следует ревьюить код, сгенерированный ИИ, в зависимости от уровня риска:

```
┌─────────────────────────────────────────────────────────┐
│                 TRUST CALIBRATION FLOW                  │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  AI generates code                                      │
│         │                                               │
│         ▼                                               │
│  ┌──────────────┐                                       │
│  │ What type?   │                                       │
│  └──────────────┘                                       │
│    │    │    │                                          │
│    ▼    ▼    ▼                                          │
│  Boiler Business Security                               │
│  -plate  logic   critical                               │
│    │      │        │                                    │
│    ▼      ▼        ▼                                    │
│  Skim   Test +   Full review                            │
│  only   review   + tools                                │
│    │      │        │                                    │
│    └──────┴────────┘                                    │
│            │                                            │
│            ▼                                            │
│    Tests pass? ──No──► Debug & fix                      │
│            │                                            │
│           Yes                                           │
│            │                                            │
│            ▼                                            │
│        Ship it                                          │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

→ Источник: [ultimate-guide.md:1182](../ultimate-guide.md)

---

<a id="12-adoption-decision-tree"></a>

## 12. Дерево решений внедрения

Как выбрать стратегию внедрения Claude Code:

```
Starting Claude Code?
│
├─ Need to ship today?
│   └─ YES → Turnkey Quickstart
│   └─ NO ↓
│
├─ Team needs shared conventions?
│   └─ YES → Turnkey + document what matters to you
│   └─ NO ↓
│
├─ Want to understand before configuring?
│   └─ YES → Autonomous Learning Path
│   └─ NO → Turnkey, adjust as you go
```

→ Источник: [adoption-approaches.md:51](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/roles/adoption-approaches.md)

---

<a id="13-methodology-selection"></a>

## 13. Выбор методологии

Какую методологию разработки применять:

```
┌─ "I want quality code" ────────────→ workflows/tdd-with-claude.md
│
├─ "I want to spec before code" ─────→ workflows/spec-first.md
│
├─ "I need to plan architecture" ────→ workflows/plan-driven.md
│
├─ "I'm iterating on something" ─────→ workflows/iterative-refinement.md
│
└─ "I need methodology theory" ──────→ methodologies.md
```

→ Источник: [methodologies.md:24](./methodologies.md)

---

<a id="14-research--spec--code"></a>

## 14. Исследование → спецификация → код

Использование Perplexity для исследования, затем Claude Code для реализации:

```
┌─────────────────────────────────────────────────────────┐
│ 1. PERPLEXITY (Deep Research)                           │
│    "Research best practices for JWT refresh tokens      │
│     in Next.js 15. Include security considerations,     │
│     common pitfalls, and library recommendations."      │
│                                                         │
│    → Output: 2000-word spec with sources               │
└───────────────────────────┬─────────────────────────────┘
                            ↓ Export as spec.md
┌─────────────────────────────────────────────────────────┐
│ 2. CLAUDE CODE                                          │
│    > claude                                             │
│    "Implement JWT refresh tokens following spec.md.     │
│     Use the jose library as recommended."               │
│                                                         │
│    → Output: Working implementation with tests         │
└─────────────────────────────────────────────────────────┘
```

→ Источник: [ai-ecosystem.md:155](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/ecosystem/ai-ecosystem.md)

---

<a id="15-review-auto-correction-loop"></a>

## 15. Цикл автоисправления ревью

Итеративный паттерн код-ревью, в котором Claude ревьюит, исправляет и ревьюит снова:

```
┌─────────────────────────────────────────┐
│   Review Auto-Correction Loop           │
│                                          │
│   Review (identify issues)               │
│        ↓                                 │
│   Fix (apply corrections)                │
│        ↓                                 │
│   Re-Review (verify fixes)               │
│        ↓                                 │
│   Converge (minimal changes) → Done      │
│        ↑                                 │
│        └──── Repeat (max iterations)     │
└─────────────────────────────────────────┘
```

→ Источник: [iterative-refinement.md:354](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/workflows/iterative-refinement.md)

---

<a id="16-pdf-pipeline-stack"></a>

## 16. Стек конвейера PDF

Стек Quarto + Typst для генерации профессиональных PDF:

```
┌─────────────────────────────────────────────────┐
│                  Your .qmd File                 │
│         (Markdown + YAML frontmatter)           │
└─────────────────────────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────┐
│                    Quarto                       │
│           (Document rendering engine)           │
│         • Processes YAML metadata               │
│         • Handles extensions                    │
│         • Manages output formats                │
└─────────────────────────────────────────────────┘
                        │
          ┌─────────────┴─────────────┐
          ▼                           ▼
┌─────────────────────┐    ┌─────────────────────┐
│       Pandoc        │    │       Typst         │
│   (MD → AST → ?)    │    │  (Typography/PDF)   │
│  • Markdown parser  │    │  • Modern engine    │
│  • AST transforms   │    │  • Fast compilation │
│  • Format bridges   │    │  • No LaTeX needed  │
└─────────────────────┘    └─────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────┐
│                  document.pdf                   │
│        (Professional typography output)         │
└─────────────────────────────────────────────────┘
```

→ Источник: [pdf-generation.md:58](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/workflows/pdf-generation.md)

---

<a id="17-tdd-red-green-refactor-cycle"></a>

## 17. Цикл TDD red-green-refactor

Итеративный цикл, лежащий в основе разработки через тестирование (Test-Driven Development):

```
                    ┌──────────────────────────┐
                    │                          │
                    ▼                          │
            ┌──────────────┐                   │
            │   🔴 RED      │                   │
            │              │                   │
            │  Write a     │                   │
            │  failing     │                   │
            │  test        │                   │
            └──────┬───────┘                   │
                   │                           │
                   │ Tests FAIL                │
                   │ (expected)                │
                   ▼                           │
            ┌──────────────┐                   │
            │   🟢 GREEN   │                   │
            │              │                   │
            │  Write       │                   │
            │  minimal     │                   │
            │  code to     │                   │
            │  pass        │                   │
            └──────┬───────┘                   │
                   │                           │
                   │ Tests PASS                │
                   │ (minimal)                 │
                   ▼                           │
            ┌──────────────┐                   │
            │   🔵 REFACTOR│                   │
            │              │                   │
            │  Clean up    │                   │
            │  while tests │                   │
            │  stay green  │                   │
            └──────┬───────┘                   │
                   │                           │
                   │ Next feature              │
                   └───────────────────────────┘

Key rules:
  RED    → Test must FAIL before writing implementation
  GREEN  → Write ONLY enough code to pass (no more)
  REFACTOR → Improve structure, tests must stay green
  REPEAT → One feature at a time, always in this order
```

> Источник: [workflows/tdd-with-claude.md:78](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/workflows/tdd-with-claude.md)

---

<a id="18-uval-protocol-flow"></a>

## 18. Протокол UVAL

Систематический подход к обучению с ИИ без потери квалификации:

```
  ┌────────────────────────────────────────────────────────────┐
  │                    UVAL PROTOCOL                           │
  │         (Use AI without losing your edge)                  │
  └────────────────────────────────────────────────────────────┘

  ┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
  │    U     │     │    V     │     │    A     │     │    L     │
  │UNDERSTAND│────→│  VERIFY  │────→│  APPLY   │────→│  LEARN   │
  │          │     │          │     │          │     │          │
  │ 15-min   │     │ Can you  │     │ Modify   │     │ Capture  │
  │ rule:    │     │ explain  │     │ the code │     │ insights │
  │          │     │ it back? │     │ yourself │     │ for long │
  │ 1.State  │     │          │     │          │     │ term     │
  │   problem│     │ Test:    │     │ Tasks:   │     │          │
  │ 2.Brain- │     │ explain  │     │ • Extend │     │ Methods: │
  │   storm  │     │ to a     │     │ • Modify │     │ • Notes  │
  │ 3.Find   │     │ colleague│     │ • Debug  │     │ • Teach  │
  │   gaps   │     │ without  │     │ • Adapt  │     │ • Blog   │
  │ 4.Ask    │     │ looking  │     │   to new │     │ • Review │
  │   smart  │     │ at code  │     │   context│     │   later  │
  └──────────┘     └──────────┘     └──────────┘     └──────────┘
       │                                                   │
       │              ◄── Repeat per concept ──►           │
       └───────────────────────────────────────────────────┘

  If VERIFY fails → go back to UNDERSTAND (you copied, didn't learn)
  If APPLY fails  → go back to VERIFY (you memorized, didn't understand)
```

> Источник: [learning-with-ai.md:208](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/roles/learning-with-ai.md)

---

<a id="19-security-3-layer-defense"></a>

## 19. Трехуровневая защита безопасности

Полный документ по безопасности (security-hardening.md), организованный как три уровня защиты:

```
  ┌─────────────────────────────────────────────────────────────┐
  │                  SECURITY 3-LAYER DEFENSE                   │
  ├─────────────────────────────────────────────────────────────┤
  │                                                             │
  │  TIME ──────────────────────────────────────────────────►   │
  │         Before              During             After        │
  │                                                             │
  │  ┌─────────────────┐ ┌─────────────────┐ ┌───────────────┐ │
  │  │ LAYER 1         │ │ LAYER 2         │ │ LAYER 3       │ │
  │  │ PREVENTION      │ │ DETECTION       │ │ RESPONSE      │ │
  │  │                 │ │                 │ │               │ │
  │  │ • MCP vetting   │ │ • Prompt inject │ │ • Secret      │ │
  │  │   workflow      │ │   detection     │ │   rotation    │ │
  │  │ • Version       │ │ • Output        │ │ • MCP         │ │
  │  │   pinning       │ │   scanning      │ │   isolation   │ │
  │  │ • .claudeignore │ │ • Anomaly       │ │ • History     │ │
  │  │ • Input hooks   │ │   monitoring    │ │   rewriting   │ │
  │  │ • Safe MCP list │ │ • Secret leak   │ │ • Incident    │ │
  │  │ • Permissions   │ │   detection     │ │   reporting   │ │
  │  │ • Integrity     │ │ • Unicode/ANSI  │ │ • Post-mortem │ │
  │  │   scanning      │ │   filtering     │ │   & rotation  │ │
  │  │                 │ │                 │ │               │ │
  │  │  GOAL: Block    │ │  GOAL: Catch    │ │  GOAL: Limit  │ │
  │  │  threats at     │ │  attacks in     │ │  damage and   │ │
  │  │  entry points   │ │  real-time      │ │  recover fast │ │
  │  └─────────────────┘ └─────────────────┘ └───────────────┘ │
  │                                                             │
  │  Adoption path:                                             │
  │  Solo dev    → Layer 1 basics (output scanner)              │
  │  Team        → Layer 1 + 2 (+ injection hooks)              │
  │  Enterprise  → All 3 layers (+ ZDR + verification)          │
  │                                                             │
  └─────────────────────────────────────────────────────────────┘
```

> Источник: [security-hardening.md:24/205/345](../security/security-hardening.md)

---

<a id="20-secret-exposure-timeline"></a>

## 20. Хронология утечки секрета

Экстренное реагирование, когда секрет (API-ключ, токен, пароль) оказался раскрыт:

```
  SECRET EXPOSED — Emergency Response Timeline
  ═══════════════════════════════════════════════════════════

  0 min                15 min              1 hour             24 hours
  │                    │                   │                  │
  ▼                    ▼                   ▼                  ▼
  ┌──────────────────┐ ┌─────────────────┐ ┌────────────────┐
  │ ⏱️ FIRST 15 MIN   │ │ ⏱️ FIRST HOUR    │ │ ⏱️ FIRST 24H    │
  │ Stop the         │ │ Assess damage   │ │ Remediate      │
  │ bleeding         │ │                 │ │                │
  │                  │ │ 3. Audit git    │ │ 6. Rotate ALL  │
  │ 1. REVOKE key    │ │    history      │ │    related     │
  │    immediately   │ │    (rewrite if  │ │    credentials │
  │    (AWS/GH/      │ │     pushed)     │ │                │
  │     Stripe)      │ │                 │ │ 7. Notify team │
  │                  │ │ 4. Scan deps    │ │    /compliance │
  │ 2. Confirm       │ │    for leaked   │ │    (GDPR/SOC2) │
  │    exposure      │ │    keys         │ │                │
  │    scope         │ │                 │ │ 8. Document    │
  │    (local or     │ │ 5. Check CI/CD  │ │    incident    │
  │     pushed?)     │ │    logs         │ │    timeline    │
  │                  │ │                 │ │                │
  └──────────────────┘ └─────────────────┘ └────────────────┘

  SEVERITY GUIDE:
  ┌─────────────────────────────────────────────────────────┐
  │ Local only (not pushed)  → Revoke + rotate (steps 1-2) │
  │ Pushed to remote         → Full timeline (steps 1-8)   │
  │ Public repo exposure     → Assume compromised, rotate  │
  │                            EVERYTHING, check for abuse  │
  └─────────────────────────────────────────────────────────┘
```

> Источник: [security-hardening.md:347](../security/security-hardening.md)

---

*Назад к [Guide README](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/README.md) | [Шпаргалка](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/cheatsheet.md) | [Main README](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/README.md)*
