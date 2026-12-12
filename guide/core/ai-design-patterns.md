---
title: "AI Design Patterns for Claude Code: Implementation Reference"
description: "Implementation cards for AI design patterns in Claude Code, with the mechanism, failure mode and verification check for each pattern."
tags: [guide, agents, architecture, patterns, hooks, subagents]
keywords:
  - "AI design patterns"
  - "agent design patterns"
  - "GoF patterns for AI agents"
  - "agent harness patterns"
  - "Claude Code design patterns"
---

> 🇷🇺 Неофициальный перевод на русский. Оригинал: [guide/core/ai-design-patterns.md](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/core/ai-design-patterns.md) — Florian Bruniaux, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.ru). Перевод машинный (Qwen) с выборочной вычиткой; при расхождении верен оригинал.


# Паттерны проектирования ИИ для Claude Code: справочник по реализации

Обращайтесь к этим карточкам, когда реализуете или проверяете паттерн в обвязке агента. В каждой карточке назван механизм Claude Code, указано, где аналогия даёт сбой, и приведена проверка, которую можно выполнить. Чтобы сравнить кандидатов перед выбором, начните с [визуального подбора паттернов](https://cc.bruniaux.com/ai-design-patterns/#choose).

> **Работа в процессе:** соответствие между двумя словарями носит предварительный характер. Эти соответствия — прочтение, которое предлагается обсуждать и исправлять, и они будут меняться вместе с Claude Code и источниками. Если какое-то соответствие не работает в вашем случае, [откройте issue](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/issues) с описанием случая, в котором оно даёт сбой. Исследование, стоящее за этим, опирается и на два локальных исследовательских инструмента автора, помогающих находить и цитировать первоисточники: [youtube-video-insights](https://github.com/FlorianBruniaux/youtube-video-insights) — searchable-транскрипты докладов с конференций с временными метками, и [paper-insights](https://github.com/FlorianBruniaux/paper-insights) — локальный корпус статей с проверенными цитатами.
>
> **Статус:** Стандартного соответствия не существует. Опубликованные сопоставления сходятся в одних парах и расходятся в других, и ни один из прочитанных для этой страницы источников не отображает классические паттерны на механизмы Claude Code, кроме хуков и CLAUDE.md. Каждая остальная запись в колонке Claude Code — это соответствие данного руководства, помеченное `Our mapping`. Механизмы сверены с [официальной документацией](https://code.claude.com/docs/llms-full.txt) (последняя проверка — 2026-10-27). Страница обновлена 2026-10-28.
>
> **Для чего эта страница:** объяснять разработчикам дизайн агента на знакомом им языке и сверять дизайн с режимами отказа, которые несёт каждый паттерн. Компоненты обвязки описаны в [Agent Harness Engineering](./agent-harness.md). Контракты циклов и графов — в [Loop & Graph Engineering](./loop-graph-engineering.md). Паттерны внутри одного скилла — в [Skill Design Patterns](./skill-design-patterns.md).

Таблицы на этой странице создаются из [`machine-readable/ai-design-patterns.json`](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/machine-readable/ai-design-patterns.json) скриптом `scripts/build-ai-design-patterns.py`. Правьте набор данных, а не таблицы.

## Содержание

1. [Коротко](#tldr)
2. [Преемственность](#lineage)
3. [Как читать](#how-to-read)
4. [Соответствия](#crosswalk)
5. [Карточки паттернов](#pattern-cards)
6. [Где аналогия даёт сбой](#where-the-analogy-breaks)
7. [Собственные паттерны агентов](#native-agent-patterns)
8. [Выбор паттерна](#choose-a-pattern)
9. [Антипаттерны](#anti-patterns)
10. [Классическая сторона](#classic-side)
11. [Дальнейшее чтение](#further-reading)
12. [Источники](#sources)

---

<a id="tldr"></a>

## Коротко

- Классические паттерны из этой таблицы по-прежнему описывают агентные системы, но компонент в середине — теперь модель, которая принимает решения во время выполнения. Паттерну, который полагался на фиксированный порядок или гарантированный вызов, нужен рядом детерминированный контроль.
- В Claude Code наиболее чётко задокументированный механизм у соответствий: Observer → хукам, Memento → контрольным точкам, Mediator → основному разговору, координирующему под-агентов, Bulkhead → контексту под-агентов и изоляции через worktree. Ограничения по ходам и по бюджету дают ограниченный по времени и объёму выполнение — статическую половину Circuit Breaker: они останавливают прогон, но не обнаруживают сбои. Лишь Observer и Facade названы источником; остальные — соответствие данного руководства.
- Два распространённых предположения неверны в деталях. Хуки на одно и то же событие выполняются параллельно, поэтому не образуют цепочку. Контрольные точки отслеживают только правки файлов, сделанные Claude, так что откат не отменяет shell-команды и удалённые эффекты.
- Каждая карточка классического паттерна заканчивается проверкой, которую можно выполнить.

<a id="lineage"></a>

## Преемственность

![Three generations of design patterns, framed by who chooses the structure: objects in 1994 (Observer, Strategy, Command; a developer writes how objects collaborate), services in 2003 (Router, Scatter-Gather, Pipes and Filters; services exchange messages and survive partial failure), and agents in 2024 (Orchestrator-workers, Evaluator-optimizer, Context isolation; a harness steers a model that picks its next step).](../images/ai-design-patterns/lineage-en.webp)

Три поколения паттернов решают один и тот же род проблем на разных масштабах:

- **Паттерны объектов** (Gamma, Helm, Johnson, Vlissides, 1994) описывают, как объекты взаимодействуют внутри одной программы. Структуру пишет разработчик — даже когда она подменяет поведение во время выполнения, как это делает Strategy.
- **Паттерны интеграции и распределённых систем** ([Enterprise Integration Patterns](https://www.enterpriseintegrationpatterns.com/) Хоупа и Вулфа, 2003, и последовавшие за ними паттерны отказоустойчивости) описывают, как службы обмениваются сообщениями и переживают частичные отказы.
- **Паттерны агентов** ([Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) от Anthropic, 2024, и последующие каталоги) описывают, как обвязка (harness) направляет модель, которая сама выбирает своё следующее действие.

Джия Хуан в [Pattern Evolution](https://kage-ai.com/research/pattern-evolution/) представляет третий шаг как сдвиг в том, кто выбирает структуру: разработчик, который её пишет, или модель, которая выбирает следующий шаг во время работы, располагая неполной информацией. Из-за этого сдвига каждая карточка ниже содержит режим отказа: классическое название описывает структуру, а карточка указывает, какое поведение обвязка больше не гарантирует.

Практики проводят ту же связь и на сценах. Фрэнк Койл (UC Berkeley) вспоминает движение 1990-х: "We now have patterns for agents, but there's also anti-patterns" ([доклад, 2:13](https://www.youtube.com/watch?v=Z-c11pV_uvU&t=133s)). Нишант Гупта (Meta Superintelligence Labs) отображает прежний слой напрямую: "Distributed systems have solved something similar for decades" ([доклад, 6:03](https://www.youtube.com/watch?v=APh1Vx0oLmQ&t=363s)). На The Pragmatic Engineer тезис таков: агентам нужны ограничители из корпоративных паттернов — "old patterns are seeming to coming back" ([эпизод, 44:04](https://www.youtube.com/watch?v=5wks1W-auKY&t=2644s)). Доклады по отдельным паттернам приведены в каждой карточке в разделе **Watch**.

![Overview of the 29 patterns on this page in six columns: GoF creational (Factory Method, Singleton), GoF structural (Adapter, Composite, Decorator, Facade), GoF behavioral (Chain of Responsibility, Command, Mediator, Memento, Observer, Strategy, Template Method), Enterprise integration (Pipes and Filters, Content-Based Router, Scatter-Gather), Distributed and resilience (Bulkhead, Circuit Breaker, Saga, Sidecar, Event Sourcing), and Agent-native (Orchestrator-workers, Evaluator-optimizer, Plan-then-execute, Context isolation, Context compaction, Progressive disclosure, Deterministic gate, Goal loop).](../images/ai-design-patterns/overview-en.webp)

<a id="how-to-read"></a>

## Как читать

Каждая строка таблицы соответствий несёт две метки.

| Метка | Значение |
|---|---|
| `Consensus` | Два или более независимых источника отображают классический паттерн на один и тот же основной агентный аналог. Карточка может добавлять второе прочтение, уточняющее его. |
| `Single source` | Соответствие предлагает один источник. Относитесь к нему как к предложению. |
| `Divergent` | Источники отображают один и тот же классический паттерн на разные агентные аналоги. Карточка перечисляет каждое прочтение с его источником. |
| `Named by a source` | Источник называет сам механизм Claude Code. |
| `Our mapping` | Источники дают общий агентный аналог; данное руководство отображает его на Claude Code. |

Строка попадает в таблицу, только когда выполняются три условия: публичный источник отображает классический паттерн на агентный аналог, существует задокументированный механизм Claude Code и можно сформулировать режим отказа. Saga — единственное сознательное исключение: у Claude Code нет собственного механизма компенсации, и строка документирует этот пробел.

<a id="crosswalk"></a>

## Соответствия

<!-- BEGIN GENERATED: crosswalk-table -->

| Классический паттерн | Семейство | Агентный аналог | В Claude Code | Доказательность | Сопоставление |
|---|---|---|---|---|---|
| [Factory Method](#factory-method) | GoF, порождающие | Порождение под-агента из именованного определения | Определения под-агентов и инструмент Agent | Консенсус | Наше сопоставление |
| [Singleton](#singleton) | GoF, порождающие | Общий реестр инструментов / многослойное управление памятью: решение о том, какое состояние общее, изолированное, сохраняемое или эфемерное | Иерархия CLAUDE.md и автопамять (общее состояние, но не Singleton) | Расхождения | Наше сопоставление |
| [Adapter](#adapter) | GoF, структурные | Адаптер инструмента, открывающий модели внешнюю систему | MCP-серверы | Консенсус | Наше сопоставление |
| [Composite](#composite) | GoF, структурные | Агент, который делегирует задачи агентам, умеющим делегировать дальше | Вложенные под-агенты (глубина порождения) | Консенсус | Наше сопоставление |
| [Decorator](#decorator) | GoF, структурные | Guardrail, обёрнутый вокруг вызова модели / промежуточный слой инъекции контекста, обогащающий каждый запрос | Хуки UserPromptSubmit и PostToolUse | Расхождения | Наше сопоставление |
| [Facade](#facade) | GoF, структурные | Файл инструкций проекта как единая точка входа для соглашений | CLAUDE.md | Один источник | Назван источником |
| [Chain of Responsibility](#chain-of-responsibility) | GoF, поведенческие | Хук или конвейер разрешений перед вызовами инструментов / цепочка агентов, где каждый обрабатывает то, что может, а остальное передаёт дальше | Правила разрешений: сначала deny, затем ask, потом allow | Расхождения | Наше сопоставление |
| [Command](#command) | GoF, поведенческие | Вызов инструмента: именованное действие со структурированными аргументами | Вызовы инструментов и хуки PreToolUse | Консенсус | Наше сопоставление |
| [Mediator](#mediator) | GoF, поведенческие | Оркестратор, координирующий работников, которые никогда не общаются друг с другом | Главное окно разговора, координирующее под-агентов; агентные команды (экспериментально, по умолчанию выключены; обмен сообщениями напрямую, немедиатируемая альтернатива) | Консенсус | Наше сопоставление |
| [Memento](#memento) | GoF, поведенческие | Контрольная точка и откат состояния агента | Контрольные точки и /rewind | Консенсус | Наше сопоставление |
| [Observer](#observer) | GoF, поведенческие | Жизненные хуки, реагирующие на события агента | Хуки (PreToolUse, PostToolUse, Stop, SubagentStop) | Консенсус | Назван источником |
| [Strategy](#strategy) | GoF, поведенческие | Модель или подход, выбираемые под задачу / переключение стратегии во время выполнения, при котором обвязка (harness) фиксирует, почему, какой ценой и как откатить | Поле model у каждого под-агента и /model | Консенсус | Наше сопоставление |
| [Template Method](#template-method) | GoF, поведенческие | Системный промпт, задающий шаги / фиксированный каркас цикла агента со сменными шагами | Скиллы, определяющие процедуру; хук Stop как проверка финального шага | Расхождения | Наше сопоставление |
| [Pipes and Filters](#pipes-and-filters) | Enterprise integration | Конвейер, где каждый агент или вызов модели — фильтр | Print-режим в конвейере оболочки (claude -p) | Консенсус | Наше сопоставление |
| [Content-Based Router](#content-based-router) | Enterprise integration | Классификатор, направляющий запрос специализированному обработчику | Автоматическое делегирование по описанию под-агента; выбор скилла по описанию | Консенсус | Наше сопоставление |
| [Scatter-Gather](#scatter-gather) | Enterprise integration | Параллельные агенты, за которыми следует шаг синтеза | Параллельные под-агенты; динамические рабочие процессы | Консенсус | Наше сопоставление |
| [Bulkhead](#bulkhead) | Распределённые системы и отказоустойчивость | Изоляция контекста, инструментов и бюджета для каждого агента | Изоляция контекста под-агентов; isolation: worktree | Консенсус | Наше сопоставление |
| [Circuit Breaker](#circuit-breaker) | Распределённые системы и отказоустойчивость | Остановки по лимиту ходов, оценке стоимости и глубине цикла / предохранители на инструментах, моделях и собственном цикле агента | Ограниченное выполнение: --max-turns и --max-budget-usd (print-режим); maxTurns во frontmatter под-агента | Консенсус | Наше сопоставление |
| [Saga](#saga) | Распределённые системы и отказоустойчивость | Компенсирующие действия для плана агента | Нативной саги нет: контрольные точки плюс компенсирующие действия в скрипте | Консенсус | Наше сопоставление |
| [Sidecar](#sidecar) | Распределённые системы и отказоустойчивость | Обвязка (harness) агента вокруг цикла модели | Хуки, разрешения и песочница вокруг цикла | Один источник | Наше сопоставление |
| [Event Sourcing](#event-sourcing) | Распределённые системы и отказоустойчивость | Журнал трассировки как поток событий прогона агента | Транскрипты сессий и resume (сохранение разговора) | Один источник | Наше сопоставление |

<!-- END GENERATED: crosswalk-table -->

![Map of the Claude Code harness: the agent loop at the center, surrounded by hooks, permission rules, checkpoints, subagents, MCP servers, skills, CLAUDE.md, and limits. Each part is labeled with the classic pattern it plays: Observer, Chain of Responsibility, Memento, Mediator and Bulkhead, Adapter, Template Method, Facade, and Circuit Breaker.](../images/ai-design-patterns/harness-map-en.webp)

<a id="pattern-cards"></a>

## Карточки паттернов

<!-- BEGIN GENERATED: pattern-cards -->

### Factory Method

`GoF creational` `Consensus` `Our mapping`

![Factory Method card (GoF creational). Classic: A creator decides which product to build. In Claude Code: Subagent definitions and the Agent tool. Breaks when: A definition without a tools field inherits every tool. Check: Give every write-capable agent an explicit tools allowlist.](../images/ai-design-patterns/patterns/factory-method.webp)

- **Замысел классики:** пусть создатель сам решает, какой конкретный продукт создавать, за общим интерфейсом.
- **Агентная сторона:** порождение под-агента из именованного определения ([AgentPatterns.ai](https://agentpatterns.ai/patterns/agent-design/classical-se-patterns-agent-analogues/), [Esther Aznar, Ivan Garcia Villar](https://aicodingpatterns.com/patterns/patrones-gof-patrones-agenticos-mapeo-completo/))
- **В Claude Code:** [Определения под-агентов и инструмент Agent](https://code.claude.com/docs/en/sub-agents)
- **Режим отказа:** фабрика выдаёт каждому продукту весь ящик инструментов: определение под-агента без поля tools наследует все инструменты, доступные под-агентам.
- **Как проверить:** перечислите поле tools у каждого определения в .claude/agents/ и проваливайте ревью, если у агента с правом записи нет явного allowlist.

### Singleton

`GoF creational` `Divergent` `Our mapping`

![Singleton card (GoF creational). Classic: One shared instance with one global access point. In Claude Code: CLAUDE.md hierarchy and auto memory. Breaks when: Parallel writers to one memory file overwrite each other. Check: Append from two sessions at once and look for lost entries.](../images/ai-design-patterns/patterns/singleton.webp)

- **Замысел классики:** гарантировать единственный общий экземпляр компонента с глобальной точкой доступа.
- **Агентная сторона, источники не согласны:**
  - Общий реестр инструментов ([Esther Aznar, Ivan Garcia Villar](https://aicodingpatterns.com/patterns/patrones-gof-patrones-agenticos-mapeo-completo/))
  - Многослойное управление памятью: решение о том, какое состояние общее, изолированное, сохраняемое или эфемерное ([Jia Huang](https://kage-ai.com/research/pattern-evolution/))
- **В Claude Code:** [Иерархия CLAUDE.md и автопамять (общее состояние, но не Singleton)](https://code.claude.com/docs/en/memory)
- **Режим отказа:** Claude Code не даёт здесь Singleton: несколько файлов CLAUDE.md и файлов памяти загружаются и объединяются, и ничто не заставляет использовать единственный экземпляр или единственную точку доступа. Что переносится — так это риск неуправляемого общего состояния: параллельные сессии или агенты, пишущие в один и тот же файл памяти одновременно, могут затереть записи друг друга.
- **Как проверить:** запустите две сессии, обе дописывающие в один и тот же файл памяти, и проверьте, не потерялась ли какая-нибудь запись.
- **Углубиться:** [Системы памяти: нативный стек памяти Claude Code](memory-systems.md#2-native-claude-code-memory-stack) (руководство); [Постоянная память: шесть сбоев, которые никогда не поднимают ошибку](https://www.florian.bruniaux.com/guides/persistent-memory-silent-failures/) (статья автора)

### Adapter

`GoF structural` `Consensus` `Our mapping`

![Adapter card (GoF structural). Classic: Convert one interface into the one a client expects. In Claude Code: MCP servers. Breaks when: Mirroring every endpoint crowds the context with near-duplicate tools. Check: Run /mcp and /context, then defer the tools nobody used.](../images/ai-design-patterns/patterns/adapter.webp)

- **Классический замысел:** Преобразовать интерфейс существующего компонента в интерфейс, который ожидает клиент.
- **Сторона агента:** Адаптер инструмента, который предоставляет модели внешнюю систему ([Esther Aznar, Ivan Garcia Villar](https://aicodingpatterns.com/patterns/patrones-gof-patrones-agenticos-mapeo-completo/), [Marco Nissen](https://github.com/agentpatternscatalog/patterns))
- **В Claude Code:** [MCP-серверы](https://code.claude.com/docs/en/mcp)
- **Сценарий отказа:** Адаптер повторяет каждый конечный пункт вышестоящей системы, из-за чего определения инструментов заполняют контекст, а модель выбирает среди почти одинаковых инструментов.
- **Как проверить:** Выполните /mcp и /context, а затем удалите или отложите инструменты, которые не использовались ни в одной задаче последнего спринта.
- **Углубиться:** [Экосистема MCP-серверов](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/ecosystem/mcp-servers-ecosystem.md) (руководство); [MCP-серверы: чего они на самом деле стоят и когда их использовать](https://www.florian.bruniaux.com/guides/mcp-servers-token-cost/) (статья автора)
- **Смотреть:** Christian Tzolov и Dariusz Jędrzejczyk (Devoxx), [Unifying AI integration with Model Context Protocol](https://www.youtube.com/watch?v=PJOthBhLbao&t=1262s) на 21:02: докладчики объясняют, что каждый поставщик публикует свои API через слой MCP-серверов — единую обёртку (harness), которую может использовать LLM.

### Composite

`GoF structural` `Consensus` `Our mapping`

![Composite card (GoF structural). Classic: Treat one object and a tree of objects alike. In Claude Code: Nested subagents, capped by spawn depth. Breaks when: Each nesting layer multiplies token use. Check: Set the spawn depth explicitly and log every spawned subagent.](../images/ai-design-patterns/patterns/composite.webp)

- **Классический замысел:** Обращаться с одиночным объектом и деревом объектов через один и тот же интерфейс.
- **Сторона агента:** Агент, который делегирует задачи агентам, те, в свою очередь, могут делегировать снова ([AgentPatterns.ai](https://agentpatterns.ai/patterns/agent-design/classical-se-patterns-agent-analogues/), [Esther Aznar, Ivan Garcia Villar](https://aicodingpatterns.com/patterns/patrones-gof-patrones-agenticos-mapeo-completo/))
- **В Claude Code:** [Вложенные под-агенты (глубина порождения)](https://code.claude.com/docs/en/sub-agents)
- **Сценарий отказа:** Рекурсия без бюджета: каждый уровень умножает расход токенов. Claude Code ограничивает вложенность переменной CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH — её можно настроить, но нельзя убрать.
- **Как проверить:** Явно задавайте CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH для автоматизированных прогонов и записывайте порождённых под-агентов с помощью хука SubagentStop.
- **Смотреть:** Clément Escoffier и Mario Fusco (Devoxx), [From LLM orchestration to autonomous agents: Agentic AI patterns with LangChain4j](https://www.youtube.com/watch?v=SrFXsjeGc6Q&t=6741s) на 112:21: докладчики показывают агент в последовательности, который сам является циклом из двух агентов, так что рабочий процесс используется как один под-агент.

### Decorator

`GoF structural` `Divergent` `Our mapping`

![Decorator card (GoF structural). Classic: Add behavior by wrapping, in a fixed order. In Claude Code: UserPromptSubmit and PostToolUse hooks. Breaks when: Matching hooks run in parallel, so there is no fixed order. Check: Make each hook pass when it runs alone.](../images/ai-design-patterns/patterns/decorator.webp)

- **Классический замысел:** Добавить объекту поведение, обернув его, не меняя его класс.
- **Сторона агента, источники не согласны:**
  - Ограждение (guardrail), обёрнутое вокруг вызова модели ([Esther Aznar, Ivan Garcia Villar](https://aicodingpatterns.com/patterns/patrones-gof-patrones-agenticos-mapeo-completo/))
  - Промежуточный слой, внедряющий контекст и обогащающий каждый запрос ([AgentPatterns.ai](https://agentpatterns.ai/patterns/agent-design/classical-se-patterns-agent-analogues/))
- **В Claude Code:** [Хуки UserPromptSubmit и PostToolUse](https://code.claude.com/docs/en/hooks)
- **Сценарий отказа:** У классической стека декораторов фиксированный порядок. Сработавшие хуки выполняются параллельно, поэтому обёртка, предполагающая, что другая обёртка уже отработала, попадает в гонку.
- **Как проверить:** Пишите каждый хук так, чтобы он проходил при изолированном запуске, и проверяйте его с отключёнными остальными хуками.
- **Углубиться:** [Справочник событий хуков](hooks-events-reference.md) (руководство); [Маршрутизация Smart-Suggest: хук UserPromptSubmit, который добавляет в промпт подходящие скиллы](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/workflows/smart-suggest-routing.md#claude-code-architecture) (руководство)
- **Смотреть:** Mark Pollack, Christian Tzolov, Josh Long, James Ward (Devoxx), [Bootiful Spring AI](https://www.youtube.com/watch?v=Sw3PlFXfWj4&t=703s) на 11:43: докладчик объясняет советники Spring AI как фильтр или препроцессор, который оборачивает вызовы к модели и от неё и может изменять или протоколировать каждый запрос.
- **Смотреть:** Thariq Shihipar, [Claude Agent SDK [Full Workshop]](https://www.youtube.com/watch?v=TqC1qOfiVcQ&t=6430s) на 107:10: докладчик Anthropic говорит, что в Agent SDK хуки срабатывают как события и используются для детерминированной проверки или для вставки контекста.

### Facade

`GoF structural` `Single source` `Named by a source`

![Facade card (GoF structural). Classic: One simple entry point to a complex subsystem. In Claude Code: CLAUDE.md. Breaks when: CLAUDE.md is context, not enforced configuration. Check: Back each must-never rule with a hook or a deny rule.](../images/ai-design-patterns/patterns/facade.webp)

- **Классический замысел:** Предложить единую простую точку входа перед сложной подсистемой.
- **Сторона агента:** Файл инструкций проекта как единственная точка входа для соглашений ([AgentPatterns.ai](https://agentpatterns.ai/patterns/agent-design/classical-se-patterns-agent-analogues/))
- **В Claude Code:** [CLAUDE.md](https://code.claude.com/docs/en/memory)
- **Сценарий отказа:** Фасад воспринимается как контракт. В документации сказано, что Claude трактует CLAUDE.md как контекст, а не как обязательную конфигурацию: правило, записанное там, — это просьба, а не гарантия.
- **Как проверить:** Для каждого правила «ни в коем случае» в CLAUDE.md добавьте хук PreToolUse или правило запрета и тест, который его срабатывает.
- **Углубиться:** [Ваш CLAUDE.md слишком длинный](https://www.florian.bruniaux.com/blog/articles/your-claudemd-is-too-long/) (статья автора); [ctxharness: проверки, что утверждения в CLAUDE.md и правила по-прежнему соответствуют проекту](https://github.com/FlorianBruniaux/ctxharness) (проект автора); [Инструкции ИИ для команды](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/workflows/team-ai-instructions.md) (руководство)

### Chain of Responsibility

`GoF behavioral` `Divergent` `Our mapping`

![Chain of Responsibility card (GoF behavioral). Classic: Pass a request along handlers until one handles it. In Claude Code: Permission rules: deny, then ask, then allow. Breaks when: Specificity does not win: a broad deny beats a narrow allow. Check: Add a deny and a narrower allow, confirm the command stays blocked.](../images/ai-design-patterns/patterns/chain-of-responsibility.webp)

- **Классический замысел:** Передавать запрос по цепочке обработчиков, пока один из них его не обработает.
- **Сторона агента, источники не согласны:**
  - Конвейер хуков или разрешений перед вызовами инструментов ([AgentPatterns.ai](https://agentpatterns.ai/patterns/agent-design/classical-se-patterns-agent-analogues/), [Ashish Patel](https://github.com/ashishpatel26/agent-harness-engineering-pattern))
  - Агенты, соединённые в цепочку так, что каждый обрабатывает то, что может, а остальное передаёт дальше ([Esther Aznar, Ivan Garcia Villar](https://aicodingpatterns.com/patterns/patrones-gof-patrones-agenticos-mapeo-completo/))
- **В Claude Code:** [Правила разрешений: сначала deny, затем ask, затем allow](https://code.claude.com/docs/en/permissions)
- **Сценарий отказа:** Команды ожидают, что порядок решают порядок объявления или специфичность правила. В документации сказано, что правила проверяются в порядке deny, затем ask, затем allow, и специфичность этот порядок не меняет: широкое правило запрета перекрывает узкое правило разрешения.
- **Как проверить:** Добавьте в тестовый проект запрет и более конкретное разрешение для одной и той же команды и убедитесь, что команда остаётся заблокированной.

### Command

`GoF behavioral` `Consensus` `Our mapping`

![Command card (GoF behavioral). Classic: Turn a request into an object you can queue, log or check. In Claude Code: Tool calls and PreToolUse hooks. Breaks when: The model writes the arguments, and unchecked they run as written. Check: Replay an out-of-scope tool input and assert the hook blocks it.](../images/ai-design-patterns/patterns/command.webp)

- **Замысел GoF:** Превратить запрос в объект, который можно поставить в очередь, записать в журнал, проверить или отменить.
- **Сторона агента:** Вызов инструмента: именованное действие со структурированными аргументами ([Esther Aznar, Ivan Garcia Villar](https://aicodingpatterns.com/patterns/patrones-gof-patrones-agenticos-mapeo-completo/), [Ashish Patel](https://github.com/ashishpatel26/agent-harness-engineering-pattern))
- **В Claude Code:** [Вызовы инструментов и хуки PreToolUse](https://code.claude.com/docs/en/tools-reference)
- **Режим отказа:** Объект команды записывает модель. Без проверки перед отправкой некорректный или выходящий за границы аргумент выполняется в том виде, в каком записан.
- **Как проверить:** Подать хуку PreToolUse записанный вход инструмента с выходящим за границы путем и убедиться, что он блокирует выполнение.
- **Углубиться:** [Справочник событий хуков](hooks-events-reference.md) (руководство)

### Mediator

`GoF behavioral` `Consensus` `Our mapping`

![Mediator card (GoF behavioral). Classic: Components talk through one coordinator. In Claude Code: The main conversation coordinating subagents. Breaks when: Workers return transcripts and flood the coordinator's context. Check: Ask each subagent for a bounded final report.](../images/ai-design-patterns/patterns/mediator.webp)

- **Замысел GoF:** Централизовать способ взаимодействия набора компонентов, чтобы они не ссылались друг на друга напрямую.
- **Сторона агента:** Оркестратор, координирующий рабочих агентов, которые никогда не общаются друг с другом ([Esther Aznar, Ivan Garcia Villar](https://aicodingpatterns.com/patterns/patrones-gof-patrones-agenticos-mapeo-completo/), [Sarkar and Sarkar](https://arxiv.org/abs/2506.05364))
- **В Claude Code:** [Основная беседа, координирующая под-агентов](https://code.claude.com/docs/en/sub-agents); [Agent teams (экспериментально, по умолчанию выключено; обмен сообщениями между равными — неопосредованная альтернатива)](https://code.claude.com/docs/en/agent-teams)
- **Режим отказа:** Топология не контролируется, и посредник может стать узким местом. Под-агент, среди инструментов которого есть SendMessage, может напрямую отправлять сообщения другим именованным агентам — без agent teams. А если рабочие агенты возвращают полные расшифровки вместо сводок, координирующий контекст заполняется материалом, который больше никто не читает.
- **Как проверить:** Исключить SendMessage из инструментов рабочего агента, когда весь трафик должен идти через координатора; запросить у каждого под-агента итоговый отчет ограниченного объема и сравнить /context до и после делегирования.
- **Углубиться:** [Agent teams](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/workflows/agent-teams.md) (руководство); [Межссессионный обмен сообщениями: сообщения между равными без посредника](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/workflows/cross-session-messaging.md) (руководство)
- **Смотреть:** Sandipan Bhaumik, [From Chaos to Choreography: Multi-Agent Orchestration Patterns That Actually Work](https://www.youtube.com/watch?v=2czYyrTzILg&t=529s) на 8:49: при оркестрации каждый вызов проходит через оркестратор, и агенты никогда не вызывают друг друга.

### Memento

`GoF behavioral` `Consensus` `Our mapping`

![Memento card (GoF behavioral). Classic: Snapshot the state and restore it later. In Claude Code: Checkpoints and /rewind. Breaks when: Only Claude's file edits are tracked, not Bash or external changes. Check: Edit a file with Bash, rewind, and the change is still there.](../images/ai-design-patterns/patterns/memento.webp)

- **Замысел GoF:** Зафиксировать состояние объекта, чтобы позже восстановить его, не раскрывая внутренних деталей.
- **Сторона агента:** Контрольная точка и откат состояния агента ([AgentPatterns.ai](https://agentpatterns.ai/patterns/agent-design/classical-se-patterns-agent-analogues/), [Ashish Patel](https://github.com/ashishpatel26/agent-harness-engineering-pattern))
- **В Claude Code:** [Контрольные точки и /rewind](https://code.claude.com/docs/en/checkpointing)
- **Режим отказа:** Снимок неполный. В документации указано, что контрольные точки отслеживают только изменения, внесенные через инструменты редактирования файлов Claude; команды Bash и внешние процессы в них не попадают, и изменения, сделанные фоновым под-агентом, обычно тоже.
- **Как проверить:** Изменить с помощью команды Bash файл, который Claude в этой сессии не редактировал, выполнить откат и убедиться, что изменение сохранилось. Перед рискованной работой в оболочке или делегированными правками делайте коммит через git.
- **Смотреть:** Hamza Tahir, [Your Agents Need a Save Button](https://www.youtube.com/watch?v=bZISsg7H7DA&t=14s) на 0:14: докладчик утверждает, что агентам нужна кнопка сохранения — контрольные точки времени выполнения, позволяющие воспроизводить, сравнивать и принимать решения, вместо расшифровок только для чтения.

### Observer

`GoF behavioral` `Consensus` `Named by a source`

![Observer card (GoF behavioral). Classic: Subscribers are notified when state changes. In Claude Code: Hooks on PreToolUse, PostToolUse, Stop and SubagentStop. Breaks when: Hooks that assume an order, while matching hooks run in parallel. Check: Run each hook alone on a recorded event.](../images/ai-design-patterns/patterns/observer.webp)

- **Замысел GoF:** Автоматически уведомлять подписчиков, когда subject меняет состояние.
- **Сторона агента:** Хуки жизненного цикла, реагирующие на события агента ([AgentPatterns.ai](https://agentpatterns.ai/patterns/agent-design/classical-se-patterns-agent-analogues/), [Esther Aznar, Ivan Garcia Villar](https://aicodingpatterns.com/patterns/patrones-gof-patrones-agenticos-mapeo-completo/))
- **В Claude Code:** [Хуки (PreToolUse, PostToolUse, Stop, SubagentStop)](https://code.claude.com/docs/en/hooks)
- **Режим отказа:** Подписчики предполагают порядок выполнения. В документации указано, что подходящие хуки выполняются параллельно, что Claude Code объединяет их выходные данные после завершения всех, и что для решений о разрешениях применяется самый ограничительный результат: отказ (deny) одного хука не останавливает побочные эффекты хука-«брата».
- **Как проверить:** Запустить каждый хук по отдельности на записанном поле событий; хук, который проходит только после другого, — не наблюдатель.
- **Углубиться:** [Справочник событий хуков](hooks-events-reference.md) (руководство); [Claude Code под капотом](https://www.florian.bruniaux.com/blog/articles/claude-code-under-the-hood/) (статья автора)
- **Смотреть:** Cole Medin, [Watch This If Your Coding Agent is Ignoring Your Rules (You Need Hooks)](https://www.youtube.com/watch?v=msfMqW92Y8Q&t=44s) на 0:44: докладчик определяет хуки как действия, гарантированно срабатывающие на события агента, — например, непосредственно перед чтением файла или когда беседа останавливается.

### Strategy

`GoF behavioral` `Consensus` `Our mapping`

![Strategy card (GoF behavioral). Classic: Swap the algorithm behind one interface. In Claude Code: The model field per subagent and /model. Breaks when: The model switches silently, with no record of cost or origin. Check: Pin the model per subagent and review /usage after the run.](../images/ai-design-patterns/patterns/strategy.webp)

- **Классический замысел:** Подменить один алгоритм другим за одним и тем же интерфейсом прямо во время выполнения.
- **Сторона агента, сначала основное прочтение:**
  - Модель или подход выбираются под задачу ([AgentPatterns.ai](https://agentpatterns.ai/patterns/agent-design/classical-se-patterns-agent-analogues/), [Esther Aznar, Ivan Garcia Villar](https://aicodingpatterns.com/patterns/patrones-gof-patrones-agenticos-mapeo-completo/))
  - Переключение стратегии во время выполнения, при котором обвязка (harness) фиксирует причину, стоимость и способ отката ([Jia Huang](https://kage-ai.com/research/pattern-evolution/))
- **В Claude Code:** [поле model у каждого под-агента и /model](https://code.claude.com/docs/en/model-config)
- **Сценарий отказа:** Стратегия меняется молча. Потом никто не скажет, какая модель дала какой результат и во что обошёлся переход.
- **Как проверить:** Закрепите модель в определении каждого под-агента, а после прогона сверьтесь с /usage или с транскриптом сессии.
- **Углубиться:** [agent-router-core: экспериментальный CLI детерминированной маршрутизации для агентных рабочих процессов](https://github.com/FlorianBruniaux/agent-router-core) (проект автора); [cc-copilot-bridge: маршрутизация между несколькими поставщиками для Claude Code](https://ccbridge.bruniaux.com/) (проект автора); [Измеряем собственное использование ИИ: три счётчика — три разных ответа](https://www.florian.bruniaux.com/blog/articles/real-cost-of-ai-measuring-your-own-usage/) (статья автора)
- **Смотреть:** Archana Kamath и Tyler Gillam, [Preferences Over Benchmarks: Model Routing](https://www.youtube.com/watch?v=FvxY8oPoI8o&t=106s) на 1:46: докладчица доказывает, что одна модель на все задачи — это избыточно, а маршрутизация каждой задачи к подходящей модели снижает и стоимость, и риск.

### Template Method

`GoF behavioral` `Divergent` `Our mapping`

![Template Method card (GoF behavioral). Classic: A fixed skeleton calls the steps. In Claude Code: Skills that define a procedure, plus a Stop hook. Breaks when: A prose skeleton is not enforced, so steps get skipped. Check: Block completion with a Stop hook when the artifact is missing.](../images/ai-design-patterns/patterns/template-method.webp)

- **Классический замысел:** Зафиксировать каркас алгоритма, а часть шагов оставить на усмотрение подклассов.
- **Сторона агента, источники не согласны:**
  - Системный промпт, задающий шаги ([Esther Aznar, Ivan Garcia Villar](https://aicodingpatterns.com/patterns/patrones-gof-patrones-agenticos-mapeo-completo/))
  - Фиксированный каркас цикла агента с подменяемыми шагами ([Ashish Patel](https://github.com/ashishpatel26/agent-harness-engineering-pattern))
- **В Claude Code:** [Скиллы, определяющие процедуру](https://code.claude.com/docs/en/skills); [хук Stop как проверка завершающего шага](https://code.claude.com/docs/en/hooks)
- **Сценарий отказа:** Прозаический каркас не исполняется принудительно: модель может пропустить шаг или переставить его, тогда как базовый класс сам вызывает свои шаги.
- **Как проверить:** Дайте последнему шагу артефакт (файл, запуск тестов) и блокируйте завершение хуком Stop, когда артефакта нет.
- **Углубиться:** [Паттерны проектирования скиллов](skill-design-patterns.md) (руководство); [TDD с Claude](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/workflows/tdd-with-claude.md) (руководство); [TDD с Claude Code](https://www.florian.bruniaux.com/guides/tdd-with-claude-code/) (статья автора)
- **Смотреть:** Cole Medin, [Stripe's Coding Agents Ship 1,300 PRs EVERY Week - Here's How They Do It](https://www.youtube.com/watch?v=NMWgXvm--to&t=421s) на 7:01: докладчик описывает blueprint'ы Stripe: скиллы агентов, переплетённые с детерминированным кодом в фиксированном рабочем процессе.

### Pipes and Filters

`Enterprise integration` `Consensus` `Our mapping`

![Pipes and Filters card (Enterprise integration). Classic: Steps connected by channels, one after another. In Claude Code: claude -p in a shell pipeline. Breaks when: Free text from one step is misread by the next. Check: Use JSON output and validate it between steps.](../images/ai-design-patterns/patterns/pipes-and-filters.webp)

- **Классический замысел:** Обрабатывать сообщение через последовательность независимых шагов, соединённых каналами.
- **Сторона агента:** Конвейер, в котором каждый агент или вызов модели — фильтр ([Roan Brasil](https://github.com/roanbrasil/agents-integration-patterns), [Marco Nissen](https://github.com/agentpatternscatalog/patterns))
- **В Claude Code:** [Print-режим в оболочечном конвейере (claude -p)](https://code.claude.com/docs/en/headless)
- **Сценарий отказа:** Фильтр выдаёт свободный текст, следующий фильтр понимает его неверно — и ошибка уходит дальше по конвейеру.
- **Как проверить:** Передавайте между шагами --output-format json и проверяйте форму ответа, прежде чем запустить следующий фильтр.
- **Углубиться:** [Рабочие процессы GitHub Actions](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/workflows/github-actions.md) (руководство)
- **Смотреть:** Mark Pollack, Christian Tzolov, Josh Long, James Ward (Devoxx), [Bootiful Spring AI](https://www.youtube.com/watch?v=Sw3PlFXfWj4&t=2291s) на 38:11: докладчик подаёт git log на вход claude -p, чтобы получить примечания к релизу, и называет это тем же самым Pipes and Filters.
- **Смотреть:** Kevin Dubois и Mario Fusco (Devoxx), [Agentic AI Patterns](https://www.youtube.com/watch?v=X9baI7RBhqk&t=491s) на 8:11: докладчики представляют последовательность — вызовы агентов одного за другим, она же цепочка промптов (prompt chaining).

### Content-Based Router

`Enterprise integration` `Consensus` `Our mapping`

![Content-Based Router card (Enterprise integration). Classic: Route each message by its content. In Claude Code: Delegation and skill selection by description. Breaks when: Overlapping descriptions route the same request differently. Check: Rerun a routing test set after every description change.](../images/ai-design-patterns/patterns/content-based-router.webp)

- **Классический замысел:** Направлять каждое сообщение к пункту назначения по его содержимому.
- **Сторона агента:** Классификатор, который отправляет запрос специализированному обработчику ([Roan Brasil](https://github.com/roanbrasil/agents-integration-patterns), [Anthropic](https://www.anthropic.com/engineering/building-effective-agents))
- **В Claude Code:** [Автоматическое делегирование по описанию под-агента](https://code.claude.com/docs/en/sub-agents); [выбор скилла по описанию](https://code.claude.com/docs/en/skills)
- **Сценарий отказа:** Перекрывающиеся описания направляют один и тот же запрос разным обработчикам от прогона к прогону.
- **Как проверить:** Держите набор промптов для маршрутизации с ожидаемым под-агентом или скиллом и прогоняйте его после каждой правки описания.
- **Углубиться:** [BM25-маршрутизатор шаг за шагом](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/workflows/smart-suggest-routing.md#bm25-router-step-by-step) (руководство); [рабочий хук маршрутизации BM25](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/examples/hooks/bm25-routing/README.md) (шаблон); [cc-skill-usage: считает реальные вызовы Skill по транскриптам](https://github.com/FlorianBruniaux/cc-skill-usage) (проект автора)
- **Смотреть:** Goulven Le Dû (Doctolib), [Alfred le système Agentic AI de Doctolib au service des professionnels de santé](https://www.youtube.com/watch?v=uTM3fRgbUN0&t=252s) на 4:12: у Alfred из Doctolib есть агент маршрутизации, который с помощью модели классификации намерений отправляет каждый запрос специализированному агенту.
- **Смотреть:** Renato Guerra Cavalcanti (Devoxx), [Akka: an enterprise runtime for resilient agentic AI](https://www.youtube.com/watch?v=PrIh_9HomfI&t=821s) на 13:41: докладчик описывает маршрутизатор, который получает сообщение и решает, какому агенту его отдать, — через LLM или через обычный if с else.

![A worked Content-Based Router: the BM25 skill router, step by step. On every prompt a hook scores the text against positive and negative example prompts for each skill, and suggests up to three skills whose best positive match beats their best negative match and clears a calibrated per-skill threshold.](../images/bm25-skill-router-en.webp)

### Scatter-Gather

`Enterprise integration` `Consensus` `Our mapping`

![Scatter-Gather card (Enterprise integration). Classic: Send to many recipients and aggregate the replies. In Claude Code: Parallel subagents and dynamic workflows. Breaks when: The gather step averages contradictions, and cost grows per branch. Check: List disagreements and compare cost with a single agent.](../images/ai-design-patterns/patterns/scatter-gather.webp)

- **Классический замысел:** отправить запрос нескольким адресатам и агрегировать их ответы.
- **Агентная сторона:** параллельные агенты с последующим шагом синтеза ([Esther Aznar, Ivan Garcia Villar](https://aicodingpatterns.com/patterns/patrones-gof-patrones-agenticos-mapeo-completo/), [Roan Brasil](https://github.com/roanbrasil/agents-integration-patterns))
- **В Claude Code:** [параллельные под-агенты](https://code.claude.com/docs/en/sub-agents); [динамические рабочие процессы](https://code.claude.com/docs/en/workflows)
- **Способ отказа:** шаг сборки усредняет противоречивые ответы вместо их согласования, а расход токенов растёт с каждой веткой.
- **Как проверить:** заставьте шаг синтеза явно перечислять расхождения и сравните стоимость прогона с базовым одноагентным вариантом.
- **Дальше:** [динамические рабочие процессы](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/workflows/dynamic-workflows.md) (руководство); [Best-of-N](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/workflows/best-of-n.md) (руководство); [код-ревью несколькими провайдерами](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/workflows/multi-provider-code-review.md) (руководство)
- **Смотрите:** Renato Guerra Cavalcanti (Devoxx), [Akka: an enterprise runtime for resilient agentic AI](https://www.youtube.com/watch?v=PrIh_9HomfI&t=786s) на 13:06: докладчик описывает параллельный вызов нескольких агентов, ожидание всех результатов и передачу их суммаризатору.
- **Смотрите:** Colin (LangChain), [Dynamic Subagents: How to Run Parallel Agents Reliably in Deep Agents](https://www.youtube.com/watch?v=5AkdMangfNk&t=46s) на 0:46: в демо агент веером запускает 15 под-агентов параллельно, а затем выбирает лучший результат.

### Bulkhead

`Distributed and resilience` `Consensus` `Our mapping`

![Bulkhead card (Distributed and resilience). Classic: Isolate resources so one failure cannot sink everything. In Claude Code: Subagent context isolation and worktrees. Breaks when: The context is isolated, but the checkout is shared. Check: Give parallel writers their own worktree.](../images/ai-design-patterns/patterns/bulkhead.webp)

- **Классический замысел:** изолировать ресурсы по каждому потребителю, чтобы один отказ не утопил всю систему.
- **Агентная сторона:** изоляция контекста, инструментов и бюджета для каждого агента ([Esther Aznar, Ivan Garcia Villar](https://aicodingpatterns.com/patterns/patrones-gof-patrones-agenticos-mapeo-completo/), [Jia Huang](https://kage-ai.com/research/pattern-evolution/))
- **В Claude Code:** [изоляция контекста под-агентов](https://code.claude.com/docs/en/sub-agents); [isolation: worktree](https://code.claude.com/docs/en/worktrees)
- **Способ отказа:** изолируется только контекст. Параллельные агенты по-прежнему работают в одном checkout и перезаписывают файлы друг друга.
- **Как проверить:** дайте параллельным под-агентам с правом записи `isolation: worktree` и убедитесь, что git status в основном checkout остаётся чистым во время прогона.
- **Дальше:** [изоляция в песочнице](../security/sandbox-isolation.md) (руководство); [plan-execute: запуск 20+ агентов на миграции (изоляция через worktree)](https://www.florian.bruniaux.com/guides/plan-execute-migrations/) (статья автора); [wt-sweep: находит Git worktree и проверяет доказательства интеграции](https://wt-sweep.bruniaux.com/) (проект автора)

### Circuit Breaker

`Distributed and resilience` `Consensus` `Our mapping`

![Circuit Breaker card (Distributed and resilience). Classic: Stop calling a failing dependency and fail fast. In Claude Code: Turn and budget caps on a run. Breaks when: Static caps, often set on one layer only. Check: Run a looping task with both caps and expect an error exit.](../images/ai-design-patterns/patterns/circuit-breaker.webp)

- **Классический замысел:** после повторяющихся отказов перестать обращаться к сбоящей зависимости и отказывать быстро.
- **Агентная сторона, сначала основное чтение:**
  - Ограничения остановки по числу ходов, оценке стоимости и глубине цикла ([AgentPatterns.ai](https://agentpatterns.ai/patterns/agent-design/classical-se-patterns-agent-analogues/), [Esther Aznar, Ivan Garcia Villar](https://aicodingpatterns.com/patterns/patrones-gof-patrones-agenticos-mapeo-completo/), [James Davies](https://github.com/jlldavies/go4-llm-design-patterns))
  - Размыкатели на инструментах, моделях и собственном цикле агента ([Jia Huang](https://kage-ai.com/research/pattern-evolution/))
- **В Claude Code:** [ограниченное выполнение: --max-turns и --max-budget-usd (print mode)](https://code.claude.com/docs/en/cli-reference); [maxTurns во frontmatter под-агента](https://code.claude.com/docs/en/sub-agents)
- **Способ отказа:** это ограниченное выполнение, а не размыкатель. Circuit breaker следит за отказами и размыкается; эти лимиты фиксируются до прогона и отказы не отслеживают. У --max-turns по умолчанию лимита нет, и он считает ходы, а не стоимость. --max-budget-usd останавливается по клиентской оценке расходов, и в документации предупреждают, что траты могут превысить лимит, — оставляйте запас.
- **Как проверить:** запустите автоматизированную задачу с установленными --max-turns и --max-budget-usd на задании, рассчитанном на зацикливание, и проверьте, что она завершилась с ошибкой и насколько заявленные расходы перешагнули лимит.
- **Дальше:** [Loop & Graph Engineering: как написать контракт цикла](loop-graph-engineering.md#2-write-a-loop-contract) (руководство); [проектирование ограниченного цикла ревью](https://www.florian.bruniaux.com/guides/bounded-code-review-loop/) (статья автора)
- **Смотрите:** Sandipan Bhaumik, [From Chaos to Choreography: Multi-Agent Orchestration Patterns That Actually Work](https://www.youtube.com/watch?v=2czYyrTzILg&t=1011s) на 16:51: докладчик применяет circuit breaker к вызовам между агентами: после повторяющихся отказов цепь размыкается, отказывает быстро, а затем полуразмыкается, чтобы проверить восстановление.
- **Смотрите:** Tisha Chawla и Susheem Koul, [FinOps for AI Agents: Who Spent All the Tokens?](https://www.youtube.com/watch?v=GJX19pNhmSw&t=1056s) на 17:36: в демо агент, превысивший бюджет на прогон, немедленно убивается, что докладчик называет простым circuit breaker.

### Saga

`Distributed and resilience` `Consensus` `Our mapping`

![Saga card (Distributed and resilience). Classic: Local steps, each with a compensating action. In Claude Code: No native saga: checkpoints plus scripted compensation. Breaks when: Rewind undoes local edits, not a push or an API call. Check: Write and test a compensation for each side effect.](../images/ai-design-patterns/patterns/saga.webp)

- **Классический замысел:** выполнить долгую транзакцию как набор локальных шагов, где у каждого шага есть компенсирующее действие на случай сбоя на следующем шаге.
- **Сторона агентов:** компенсирующие действия для плана агента ([AgentPatterns.ai](https://agentpatterns.ai/patterns/agent-design/classical-se-patterns-agent-analogues/), [Esther Aznar, Ivan Garcia Villar](https://aicodingpatterns.com/patterns/patrones-gof-patrones-agenticos-mapeo-completo/), [Jia Huang](https://kage-ai.com/research/pattern-evolution/), [Vasundra Srinivasan](https://arxiv.org/abs/2605.20173))
- **В Claude Code:** [нет родной saga: контрольные точки плюс компенсирующие действия по скрипту](https://code.claude.com/docs/en/checkpointing)
- **Сбой:** откат путают с компенсацией. Он возвращает только локальные правки файлов; push, вызов API или запись в базу остаются выполненными.
- **Как проверить:** для каждого шага плана агента, имеющего побочные эффекты, запишите его компенсирующее действие до запуска и один раз это действие протестируйте.
- **Углубиться:** [Loop & Graph Engineering: сверить прерванные побочные эффекты перед повтором](loop-graph-engineering.md#reconcile-interrupted-effects-before-retrying) (руководство); [Production safety](../security/production-safety.md) (руководство)
- **Смотреть:** Sandipan Bhaumik, [From Chaos to Choreography: Multi-Agent Orchestration Patterns That Actually Work](https://www.youtube.com/watch?v=2czYyrTzILg&t=1142s), 19:02: докладчик представляет паттерн компенсации, или saga: у каждого агента есть execute и compensate, а при сбое оркестратор идёт назад, вызывая compensate.
- **Смотреть:** Salman Munaf, [AI Agents Are Just Distributed Systems Now](https://www.youtube.com/watch?v=hD9-V56FNRI&t=730s), 12:10: докладчик говорит, что многошаговый агент, сбоящийся на середине, должен отменить всю транзакцию по всем системам и потому нуждается в определённой операции компенсации.

### Sidecar

`Distributed and resilience` `Single source` `Our mapping`

![Sidecar card (Distributed and resilience). Classic: Cross-cutting policy runs next to the service. In Claude Code: Hooks, permissions and sandboxing around the loop. Breaks when: Policy in the prompt, or a hook that fails open. Check: Name the enforcing layer for every safety rule.](../images/ai-design-patterns/patterns/sidecar.webp)

- **Классический замысел:** присоединить сквозные возможности (логирование, политики, сеть) рядом с сервисом, а не внутрь него.
- **Сторона агентов:** обвязка агента (harness) вокруг цикла модели ([Jia Huang](https://kage-ai.com/research/pattern-evolution/))
- **В Claude Code:** [хуки, разрешения и песочница вокруг цикла](https://code.claude.com/docs/en/sandboxing)
- **Сбой:** политика живёт в промпте, а не в sidecar, и тогда модель может разговорить саму себя в обход неё. Хук политики может и открыться в сторону отказа (fail open): на большинстве событий упавший или зависший по таймауту хук пропускает действие, если только он не задаёт onFailure: "block".
- **Как проверить:** перечислите каждое правило безопасности и назовите слой, который его обеспечивает: хук, правило разрешения, песочница или только промпт. Для каждого хука политики укажите на него несуществующий скрипт и убедитесь, что действие блокируется.
- **Углубиться:** [Родная песочница](../security/sandbox-native.md) (руководство); [Claude Code security: the attack surface few teams audit](https://www.florian.bruniaux.com/guides/claude-code-attack-surface/) (статья автора)

### Event Sourcing

`Distributed and resilience` `Single source` `Our mapping`

![Event Sourcing card (Distributed and resilience). Classic: Store every change as an event, replay to rebuild. In Claude Code: Session transcripts and --resume. Breaks when: The transcript keeps the conversation, not the files or services. Check: Check files, branch and services before trusting a resume.](../images/ai-design-patterns/patterns/event-sourcing.webp)

- **Классический замысел:** сохранять каждое изменение состояния как событие и перестраивать состояние, проигрывая журнал заново.
- **Сторона агентов:** журнал трассировки как поток событий запуска агента ([Jia Huang](https://kage-ai.com/research/pattern-evolution/))
- **В Claude Code:** [транскрипты сессий и возобновление (сохранение разговора)](https://code.claude.com/docs/en/sessions)
- **Сбой:** транскрипт принимают за весь журнал событий. В нём записан разговор, включая ответы модели и результаты инструментов, так что --resume перестраивает разговор, не обращаясь к модели заново. Но состояние файлов, веток и сервисов, которые сессия меняла, там не записано, восстановить его транскрипт не может, а реплики после возобновления — это новые вызовы модели.
- **Как проверить:** прежде чем полагаться на возобновлённую сессию, убедитесь, что файлы, ветка и сервисы, которые она предполагает, всё ещё совпадают, а состояние, нужное для перестроения, держите в git или в явном журнале.
- **Углубиться:** [Observability: поиск по сессиям и возобновление](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/ops/observability.md) (руководство); [AI traceability](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/ops/ai-traceability.md) (руководство); [cc-sessions: поиск и анализ истории сессий Claude Code](https://github.com/FlorianBruniaux/cc-sessions) (проект автора)
- **Смотреть:** Jonas Templestein, [Make your own event-sourced agent harness using stream processors](https://www.youtube.com/watch?v=vi-2nasppAg&t=105s), 1:45: докладчик хочет построить обвязку (harness) агента для кода, чисто event sourced, потому что агент уже ведёт журнал событий.
- **Смотреть:** Ishaan Sehgal, [The Log Is The Agent](https://www.youtube.com/watch?v=UPwGaM2MKHY&t=259s), 4:19: докладчик утверждает, что журнал — это надёжная (durable) история, из которой каждый вид агента (отладка, аудит, сжатие контекста) является проекцией.

<!-- END GENERATED: pattern-cards -->

<a id="where-the-analogy-breaks"></a>

## Где аналогия даёт сбой

![Four classic guarantees and what replaces them in an agent harness: a decorator stack with a fixed order becomes hooks that run in parallel; a memento that restores the full state becomes checkpoints that track Claude's file edits only; an event log that rebuilds the whole state becomes a transcript that keeps the conversation, not the state; a facade that enforces a contract becomes a CLAUDE.md file read as context.](../images/ai-design-patterns/analogy-breaks-en.webp)

У каждого сбоя ниже один и тот же корень: классический паттерн предполагает, что компонент посередине выполняет то, что ему дали, а модель — нет.

**Порядок не гарантирован.** Стек декораторов и цепочка обработчиков выполняются в известном порядке. Claude Code запускает хуки, подходящие под одно событие, параллельно, а для решений о разрешениях применяется самый ограничительный результат ([hooks reference](https://code.claude.com/docs/en/hooks)). Claude Code объединяет выводы после завершения всех подходящих хуков, поэтому запрет одного хука не останавливает побочные эффекты другого; отменяется только хук, достигший своего тайм-аута ([hooks guide](https://code.claude.com/docs/en/hooks-guide)). Пишите каждый хук так, чтобы он был корректен сам по себе. Правила разрешений, напротив, проверяются в документированном порядке: сначала запрет, затем спрос, потом разрешение, причём специфичность правила этот порядок не меняет ([permissions](https://code.claude.com/docs/en/permissions)).

**Откат частичен.** Memento сохраняет всё состояние, которое нужно. Контрольные точки отслеживают только изменения, внесённые через инструменты редактирования файлов Claude; изменения, сделанные командами Bash или внешними процессами, не сохраняются ([checkpointing](https://code.claude.com/docs/en/checkpointing)). Правки фонового под-агента обычно тоже остаются вне контрольных точек: откат возвращает только те файлы, которые Claude уже отредактировал в разговоре. Для всего, что выходит за эти границы, работает вопрос из Saga: каково компенсирующее действие и кто его выполнит?

**Журнал — это не всё состояние.** Система на основе событий восстанавливает своё состояние из журнала, потому что каждое изменение состояния — это событие в нём. Транскрипт Claude Code записывает разговор, включая результаты работы инструментов, так что возобновлённая сессия получает разговор обратно без новых обращений к модели. Но он не записывает файлы, ветки и сервисы, которые сессия изменила, так что восстановить их он не может, а то, что модель делает после возобновления, — это новый прогон. Храните транскрипт как журнал аудита, а состояние, нужное для восстановления, — в git или в явном журнале.

**Текст не обеспечивает исполнение.** Шаблонный метод вызывает свои шаги; фасад — это код, поэтому каждый вызов проходит через него. Скилл, перечисляющий шаги, или файл CLAUDE.md, задающий правила, — это контекст, который модель читает. В документации сказано прямо: Claude относится к CLAUDE.md как к контексту, а не к обеспечиваемой конфигурации, и для блокировки действия независимо от решения Claude отсылает к хуку PreToolUse ([memory](https://code.claude.com/docs/en/memory)).

**Наблюдатели могут накладывать вето.** Классический наблюдатель просто уведомляется и не может менять поведение своего субъекта. Хук PreToolUse может заблокировать вызов инструмента, за которым наблюдает, так что хук ближе к стражу, чем к слушателю. Но вето действует только в одну сторону: хук, вернувший разрешение, не обходит правила разрешений, и подходящее правило запрета или спроса по-прежнему применяется ([permissions](https://code.claude.com/docs/en/permissions)).

**Стражи открываются при отказе.** Классический страж, бросающий исключение, останавливает запрос. На большинстве событий хук Claude Code, который упал, не смог запуститься или превысил тайм-аут, пропускает действие, так что хук политики с неверным путём ничего не обеспечивает. Установите `"onFailure": "block"` для хука команды или HTTP-хука, чтобы повернуть это поведение; возможность доступна, начиная с Claude Code v2.1.295 ([hooks reference](https://code.claude.com/docs/en/hooks)).

**Ограничения статичны.** Классический предохранитель размыкается после повторяющихся сбоев и снова замыкается после остывания. `--max-turns`, `--max-budget-usd` и `maxTurns` — это фиксированные потолки, заданные до прогона ([CLI reference](https://code.claude.com/docs/en/cli-reference)): они ограничивают цикл, но не обнаруживают сбойную зависимость. Бюджетный потолок проверяется по оценке стоимости на стороне клиента, и документация предупреждает, что расходы могут его превысить.

**Обёртка тоже вероятностна.** Несколько источников отображают Decorator на ограничители или на внедрение контекста. Ограничитель, сам по себе являющийся вызовом модели, наследует ту неопределённость, которую должен сдерживать. Оставьте хотя бы одну детерминированную проверку на любом пути, который не имеет права дать сбой.

<a id="native-agent-patterns"></a>

## Нативные паттерны для агентов

Эти паттерны стоят близко к классическим, но зависят от двух вещей, с которыми классическим паттернам никогда не приходилось иметь дело: контекстное окно как дефицитный ресурс и модель как лицо, принимающее решения. Если строка сопоставления описывает похожий механизм, карточка называет ближайший классический паттерн и то, что меняется.

<!-- BEGIN GENERATED: native-cards -->

<a id="orchestrator-workers"></a>

### Оркестратор — исполнители

![Orchestrator-workers card (agent-native pattern). What it does: A model splits the task at runtime, delegates, and synthesizes. In Claude Code: Subagents and dynamic workflows. What is new: The model draws the decomposition, and it pays on parallel work.](../images/ai-design-patterns/patterns/orchestrator-workers.webp)

Центральная модель разбивает задачу на части во время выполнения, делегирует эти части и синтезирует результаты.

- **Что нового:** Ближайший классический паттерн: Mediator. Разница в том, что разбиение выбирает модель прямо во время прогона, а не проектировщик, рисующий его заранее. Делегирование окупается на параллельной работе: в контролируемом исследовании Google Research каждый вариант мультиагентной системы ухудшал выполнение последовательной задачи планирования на 39–70%.
- **В Claude Code:** [Subagents](https://code.claude.com/docs/en/sub-agents); [Dynamic workflows](https://code.claude.com/docs/en/workflows)
- **Источники:** [Anthropic](https://www.anthropic.com/engineering/building-effective-agents), [Claude Code docs: Subagents](https://code.claude.com/docs/en/sub-agents), [Claude Code docs: Dynamic workflows](https://code.claude.com/docs/en/workflows), [Yubin Kim, Xin Liu (Google Research)](https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/)
- **Что почитать дальше:** [Dynamic workflows](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/workflows/dynamic-workflows.md) (руководство); [Agent teams](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/workflows/agent-teams.md) (руководство); [Plan-execute: running 20+ agents on a migration](https://www.florian.bruniaux.com/guides/plan-execute-migrations/) (статья автора)
- **Смотрите:** Luke Alvoeiro, [The Multi-Agent Architecture That Actually Ships](https://www.youtube.com/watch?v=ow1we5PzK-o&t=276s) на 4:36: выступающий описывает систему Missions в Factory как оркестратор, который планирует, исполнителей, которые выполняют, и валидаторов, которые проверяют.

<a id="evaluator-optimizer"></a>

### Оценщик-оптимизатор

![Evaluator-optimizer card (agent-native pattern). What it does: One call answers, another evaluates and sends feedback. In Claude Code: A reviewer subagent and a Stop hook that runs the real tests. What is new: The judge is a model, so both sides can accept a wrong answer.](../images/ai-design-patterns/patterns/evaluator-optimizer.webp)

Один вызов даёт ответ, другой его оценивает и отправляет обратную связь — и так по циклу.

- **Что нового:** Оракул тестов — это сама модель, поэтому цикл может сойтись на неверном ответе, который устраивает обе стороны.
- **В Claude Code:** [Под-агент Reviewer с собственным контекстом](https://code.claude.com/docs/en/sub-agents); [хук Stop, который запускает настоящие тесты](https://code.claude.com/docs/en/hooks)
- **Источники:** [Anthropic](https://www.anthropic.com/engineering/building-effective-agents), [документация Claude Code: Subagents](https://code.claude.com/docs/en/sub-agents), [документация Claude Code: Hooks reference](https://code.claude.com/docs/en/hooks)
- **Углубиться:** [Best-of-N](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/workflows/best-of-n.md) (руководство); [Когда независимый рецензент оправдан](https://www.florian.bruniaux.com/blog/articles/reviewer-you-ignore/) (статья автора); [Проектирование обозреваемого цикла рецензирования с ограничением](https://www.florian.bruniaux.com/guides/bounded-code-review-loop/) (статья автора)
- **Смотреть:** Эш Прабакер и Эндрю Уилсон, [Anthropic Workshop: Build Agents That Run for Hours](https://www.youtube.com/watch?v=mR-WAvEPRwE&t=1141s) на 19:01: докладчики описывают разделение генератора и оценщика на отдельные контексты, где оценщик проверяет результат через Playwright и возвращает критику обратно.
- **Смотреть:** Люк Альвейру, [The Multi-Agent Architecture That Actually Ships](https://www.youtube.com/watch?v=ow1we5PzK-o&t=334s) на 5:34: отдельная роль валидатора проверяет работу, включая сквозное поведение, а не только читает код.

<a id="plan-then-execute"></a>

### План, затем выполнение

![Plan-then-execute card (agent-native pattern). What it does: Plan read-only before any file changes. In Claude Code: Plan mode. What is new: The plan is reviewable before any edit, the code still needs review.](../images/ai-design-patterns/patterns/plan-then-execute.webp)

Отделите фазу планирования только на чтение от фазы, которая меняет файлы.

- **Что нового:** План — это проверяемый артефакт, записанный до того, как изменён хотя бы один файл, поэтому неверный подход можно поймать до того, как он обойдётся в правки. Ревизия плана добавляет контрольную точку; она не заменяет ревью идущего следом кода, и модель, которая выполняет, может отличаться от модели, которая планировала (opusplan планирует с Opus, а выполняет с Sonnet).
- **В Claude Code:** [режим Plan](https://code.claude.com/docs/en/permission-modes)
- **Источники:** [Никола Балич и участники](https://github.com/nibzard/awesome-agentic-patterns), [документация Claude Code: Permission modes](https://code.claude.com/docs/en/permission-modes), [документация Claude Code: Model configuration](https://code.claude.com/docs/en/model-config)
- **Углубиться:** [Рабочий процесс на основе плана](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/workflows/plan-driven.md) (руководство); [Планирование на двух экземплярах](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/workflows/dual-instance-planning.md) (руководство); [План и выполнение: как 20+ агентов мигрировали проект](https://www.florian.bruniaux.com/guides/plan-execute-migrations/) (статья автора)
- **Смотреть:** Мэтт Покок, [I was an AI skeptic. Then I tried plan mode](https://www.youtube.com/watch?v=WNx-s-RxVxk&t=22s) на 0:22: докладчик планирует каждое изменение в режиме Plan, даёт ИИ выполнить план, а затем тестирует и делает коммит.

<a id="context-isolation"></a>

### Изоляция контекста

![Context isolation card (agent-native pattern). What it does: Run a noisy side task in its own context and return a summary. In Claude Code: Subagents work in their own context and report a summary. What is new: The protected resource is the context window.](../images/ai-design-patterns/patterns/context-isolation.webp)

Запустите шумную побочную задачу в собственном контексте и верните сводку её результата.

- **Что нового:** Ближайший классический паттерн — Bulkhead. Только защищаемый ресурс здесь — контекстное окно, а не потоки или соединения.
- **В Claude Code:** [Под-агенты работают в собственном контексте и отчитываются сводкой](https://code.claude.com/docs/en/sub-agents)
- **Источники:** [Ланс Мартин](https://rlancemartin.github.io/2026/01/09/agent_design/), [документация Claude Code: Subagents](https://code.claude.com/docs/en/sub-agents)
- **Углубиться:** [Инженерия обвязки (harness) агента: управление под-агентами](agent-harness.md#24-sub-agent-management) (руководство)
- **Смотреть:** Колин (LangChain), [Dynamic Subagents: How to Run Parallel Agents Reliably in Deep Agents](https://www.youtube.com/watch?v=5AkdMangfNk&t=110s) на 1:50: под-агенты дают изоляцию контекста: каждый работает в своём контекстном окне и возвращает только свои результаты, так что контекст главного агента остаётся чистым.
- **Смотреть:** Фрэнк Койл, [Anthropic's CCA Exam as a Field-Guide for Agentic Engineering](https://www.youtube.com/watch?v=Z-c11pV_uvU&t=917s) на 15:17: докладчик называет антипаттерном сброс каждой подзадачей полного вывода в основную ветку и советует вместо этого изолировать вывод подзадач.

<a id="context-compaction"></a>

### Сжатие контекста

![Context compaction card (agent-native pattern). What it does: Summarize near the window limit and continue from the summary. In Claude Code: Auto compaction and /compact. What is new: Lossy by design: CLAUDE.md, memory and the plan reload, the rest lives in the summary.](../images/ai-design-patterns/patterns/context-compaction.webp)

Когда разговор приближается к пределу окна, резюмируйте его и продолжайте от резюме.

- **Что нового:** Состояние теряет данные по замыслу: всё, что резюме отбрасывает, покидает активный контекст, пока что-нибудь не загрузит это заново. Claude Code заново подставляет проектный CLAUDE.md, автопамять, план и вызванные скиллы (с ограничением) и перечитывает до пяти последних файлов; остальной разговор выживает только как резюме.
- **В Claude Code:** [Автоматическое сжатие контекста и /compact](https://code.claude.com/docs/en/context-window)
- **Источники:** [Ланс Мартин](https://rlancemartin.github.io/2026/01/09/agent_design/), [Никола Балич и участники](https://github.com/nibzard/awesome-agentic-patterns), [документация Claude Code: Context window](https://code.claude.com/docs/en/context-window)
- **Углубиться:** [Архитектура: автоматическое сжатие контекста](architecture.md#auto-compaction) (руководство); [Системы памяти: держите историю отдельно от сжатия](memory-systems.md#keep-history-distinct-from-compaction) (руководство)
- **Смотреть:** Луи-Франсуа Бушар, Омар Солано и Самридри Вайд (Towards AI), [Context Engineering in 2026](https://www.youtube.com/watch?v=WP3hjUXd918&t=535s) на 8:55: докладчики определяют сжатие контекста как удержание наименьшего контекста, который ещё способен ответить на вопрос, и отбрасывание или сохранение остального.
- **Смотреть:** Ишаан Сегал, [The Log Is The Agent](https://www.youtube.com/watch?v=UPwGaM2MKHY&t=272s) на 4:32: докладчик объясняет, что лог может расти бесконечно, а взгляд модели — нет, поэтому лог нужно сжимать в меньшее представление с потерями.

<a id="progressive-disclosure"></a>

### Постепенное раскрытие

![Progressive disclosure card (agent-native pattern). What it does: Short descriptions first, full instructions on demand. In Claude Code: Skills and MCP tool search. What is new: A vague description hides a capability.](../images/ai-design-patterns/patterns/progressive-disclosure.webp)

Сначала загружайте короткие описания, а полные инструкции — только когда они действительно нужны.

- **Что нового:** Выбор происходит через чтение моделью описаний, поэтому расплывчатое описание скрывает возможность. Исключение — скиллы, предзагруженные через поле skills под-агента: их полное содержимое загружается при запуске.
- **В Claude Code:** [Skills: описания при старте, полное содержимое при использовании](https://code.claude.com/docs/en/skills); [поиск инструментов MCP](https://code.claude.com/docs/en/mcp)
- **Источники:** [Lance Martin](https://rlancemartin.github.io/2026/01/09/agent_design/), [Claude Code docs: Skills](https://code.claude.com/docs/en/skills), [Claude Code docs: MCP](https://code.claude.com/docs/en/mcp)
- **Углублённо:** [Паттерны проектирования скиллов](skill-design-patterns.md) (руководство); [Маршрутизация Smart-Suggest](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/workflows/smart-suggest-routing.md) (руководство); [Ваш CLAUDE.md слишком длинный](https://www.florian.bruniaux.com/blog/articles/your-claudemd-is-too-long/) (статья автора)
- **Смотреть:** Pedro Rodrigues, [Skill Issue: How We Used AI to Make Agents Actually Good at Supabase](https://www.youtube.com/watch?v=GmAQKINjv1E&t=265s) на 4:25: Докладчик говорит, что скиллы принесли постепенное раскрытие, которого не хватало инструментам MCP, и позже связывает с той же идеей поиск инструментов Claude Code для инструментов MCP.

<a id="deterministic-gate"></a>

### Детерминированный шлюз

![Deterministic gate card (agent-native pattern). What it does: What must always happen runs outside the model. In Claude Code: PreToolUse hooks and deny rules. What is new: Draw the line between suggestion and enforcement on purpose.](../images/ai-design-patterns/patterns/deterministic-gate.webp)

Все, что должно происходить всегда, выносите в код, выполняемый вне суждения модели.

- **Что нового:** Ближайшие классические паттерны — Sidecar и Chain of Responsibility. Разница в том, что остальная система вероятностная, поэтому границу между предложением и принуждением нужно проводить осознанно.
- **В Claude Code:** [Хуки PreToolUse](https://code.claude.com/docs/en/hooks); [Правила запрета разрешений](https://code.claude.com/docs/en/permissions)
- **Источники:** [Anthropic](https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more), [Claude Code docs: Memory (CLAUDE.md)](https://code.claude.com/docs/en/memory), [Claude Code docs: Hooks reference](https://code.claude.com/docs/en/hooks)
- **Углублённо:** [Справочник событий хуков](hooks-events-reference.md) (руководство); [Зелёное ревью — не шлюз слияния](https://www.florian.bruniaux.com/blog/articles/your-gate-is-decorative/) (статья автора); [Превратите повторяющиеся замечания ревью в протестированные контроли](https://www.florian.bruniaux.com/blog/articles/recurring-review-comments-controls/) (статья автора)
- **Смотреть:** Sachin Malhotra, [Give the Agent a Budget, Not a Token](https://www.youtube.com/watch?v=rbjWzZK2LU0&t=967s) на 16:07: Докладчик от Anthropic описывает прокси-слой, который считает и сравнивает, возвращает 403 при превышении бюджета или попытке удаления и не поддаётся prompt injection, чтобы отступить от правила.
- **Смотреть:** Matt Pocock, [How to actually force Claude Code to use the right CLI (don't use CLAUDE.md)](https://www.youtube.com/watch?v=3CSi8QAoN-s&t=146s) на 2:26: Докладчик использует хук PreToolUse, который блокирует вызов инструмента до его выполнения, превращая инструкции CLAUDE.md в детерминированные хуки.

<a id="goal-loop"></a>

### Цикл по цели

![Goal loop card (agent-native pattern). What it does: Keep working until a stated condition is met. In Claude Code: /goal and Stop hook continuation. What is new: A model judges the goal, so make it checkable.](../images/ai-design-patterns/patterns/goal-loop.webp)

Держите агента за работой, пока не выполнено заявленное условие завершения.

- **Что нового:** Достижение цели оценивает модель, поэтому условие должно быть проверяемым.
- **В Claude Code:** [/goal](https://code.claude.com/docs/en/goal); [Продолжение через хук Stop](https://code.claude.com/docs/en/hooks)
- **Источники:** [Nikola Balic и участники](https://github.com/nibzard/awesome-agentic-patterns), [Claude Code docs: Keep Claude working toward a goal](https://code.claude.com/docs/en/goal), [Claude Code docs: Hooks reference](https://code.claude.com/docs/en/hooks)
- **Углублённо:** [Loop & Graph Engineering](loop-graph-engineering.md) (руководство); [Проектирование ограниченного цикла ревью](https://www.florian.bruniaux.com/guides/bounded-code-review-loop/) (статья автора)
- **Смотреть:** Ash Prabaker и Andrew Wilson, [Anthropic Workshop: Build Agents That Run for Hours](https://www.youtube.com/watch?v=mR-WAvEPRwE&t=506s) на 8:26: Докладчики объясняют цикл Ralph: подать один промпт в CLI и запускать его по циклу, пока все задачи не будут выполнены, с хуком Stop и максимальным числом итераций в плагине Anthropic.

<!-- END GENERATED: native-cards -->

<a id="choose-a-pattern"></a>

## Выбор паттерна

Выбирайте по форме задачи, а затем берите простейшую структуру, проходящую её проверку, — как рекомендует руководство Anthropic.

```mermaid
flowchart TD
    A[New task for the agent] --> B{Are the steps known<br/>before the run?}
    B -- Yes --> C{Can each step's output<br/>be validated by code<br/>before the next step?}
    C -- Yes --> D[Pipes and Filters<br/>claude -p in a pipeline]
    C -- No --> E[Template Method<br/>skill + Stop hook check]
    B -- No --> F{Does the input decide<br/>which specialist runs?}
    F -- Yes --> G[Content-Based Router<br/>subagent descriptions]
    F -- No --> H{Can the work split into<br/>independent parts?}
    H -- Yes --> I[Scatter-Gather<br/>parallel subagents + synthesis]
    H -- No --> J{Is there a clear<br/>quality criterion?}
    J -- Yes --> K[Evaluator-optimizer<br/>reviewer subagent + tests]
    J -- No --> L[Orchestrator-workers<br/>plan mode first]
    I --> M[Add Bulkhead:<br/>isolation: worktree for writers]
```

Три вопроса применимы к любой ветке, каким бы ни был паттерн:

- **Какие побочные эффекты покидают машину?** Для каждого нужен прописанный компенсирующий шаг (Saga), потому что откат его не отменит.
- **Какие правила нельзя нарушать никогда?** Для каждого нужен детерминированный шлюз (хук PreToolUse или правило запрета), потому что промпт ничего не обеспечивает.
- **Что останавливает запуск?** Каждой автоматизированной ветке нужно ограниченное исполнение — статическая половина Circuit Breaker: лимит хода и лимит бюджета с запасом, заданные до запуска.

<a id="anti-patterns"></a>

## Антипаттерны

![Failure map: ten harness anti-patterns grouped in four columns. Specification and design: prompt as enforcement, unbounded loop, step repetition. Inter-agent misalignment: context flooding, unguarded shared checkout. Task verification: unverified done. Harness mechanics: rewind as rollback, ordered hooks assumption, specific allow overrides deny, untrusted content as instructions.](../images/ai-design-patterns/failure-map-en.webp)

Первые три категории происходят из таксономии MAST сбоев мультиагентных систем ([Cemri et al.](https://arxiv.org/abs/2503.13657)), которая группирует 14 режимов отказов в три категории: проблемы спецификации, рассогласование между агентами и проверка задачи (названия в таблице сокращены). Четвёртая категория охватывает механику Claude Code, которой MAST не занимается. Отнесение каждого антипаттерна к категории — трактовка данного руководства.

<!-- BEGIN GENERATED: anti-patterns-table -->

| Антипаттерн | Симптом | Исправление | Категория | Связанные паттерны |
|---|---|---|---|---|
| **Промпт как механизм принуждения** | Правило «никогда нельзя» живёт только в CLAUDE.md или в системном промпте [?]. | Детерминированный шлюз: хук PreToolUse с onFailure: "block" или правило запрета — вместе с тестом. | Проблемы спецификации | [Детерминированный шлюз](#deterministic-gate), [Facade](#facade) |
| **Затопление контекста** | Рабочие агенты возвращают в координирующий поток полные транскрипты или журналы. | Изоляция контекста: требуйте от каждого рабочего агента ограниченный итоговый отчёт. | Рассогласование между агентами | [Изоляция контекста](#context-isolation), [Mediator](#mediator) |
| **Неограниченный цикл** | У автоматизированного запуска нет лимита ни на число оборотов, ни на стоимость, ни на глубину. | Ограниченное исполнение на каждом уровне: --max-turns, --max-budget-usd с запасом, maxTurns, глубина порождения. | Проблемы спецификации | [Circuit Breaker](#circuit-breaker), [Composite](#composite) |
| **Непроверенная готовность** | Агент объявляет успех, не запустив проверку, или останавливается слишком рано. | Evaluator-optimizer с реальным тестом, принудительно применяемый хуком Stop. | Верификация задачи | [Evaluator-optimizer](#evaluator-optimizer), [Template Method](#template-method) |
| **Повторение шагов** | Агент заново выполняет уже завершённые шаги после прерывания или сброса разговора. | Устойчивый прогресс вне контекста (список задач или файл) и идемпотентные побочные эффекты. | Проблемы спецификации | [Event Sourcing](#event-sourcing), [Saga](#saga) |
| **Откат через /rewind** | Команда рассчитывает, что /rewind отменит shell-команды или удалённые эффекты. | Мышление в терминах Saga: коммиты в git перед рискованной работой и прописанная компенсация для каждого внешнего эффекта. | Механика обвязки (harness) (за пределами MAST) | [Memento](#memento), [Saga](#saga) |
| **Ожидание упорядоченных хуков** | Хук рассчитывает на то, что другой хук на то же событие уже отработал раньше. | Независимые наблюдатели: каждый хук сам решает — пропустить или заблокировать. | Механика обвязки (harness) (за пределами MAST) | [Observer](#observer), [Decorator](#decorator) |
| **Узкое разрешение переопределяет запрет** | Узкое правило разрешения добавляют, чтобы пробить брешь в широком запрете. | Правила разрешений применяются в порядке «сначала запрет, затем уточнение, затем разрешение»: вместо этого сузьте сам запрет. | Механика обвязки (harness) (за пределами MAST) | [Chain of Responsibility](#chain-of-responsibility) |
| **Общий checkout без защиты** | Параллельные агенты с правом записи редактируют одно и то же рабочее дерево. | Bulkhead: isolation: worktree для каждого записывающего агента. | Рассогласование между агентами | [Bulkhead](#bulkhead), [Scatter-Gather](#scatter-gather) |
| **Недоверенное содержимое как инструкции** | Загруженным страницам, тексту задач или выводу инструментов позволяют определять следующее действие агента. | Граница доверия: относитесь к внешнему содержимому как к данным, а инструменты записи и сети держите за правилами разрешений. | Механика обвязки (harness) (за пределами MAST) | [Sidecar](#sidecar), [Command](#command) |

<!-- END GENERATED: anti-patterns-table -->

<a id="classic-side"></a>

## Классическая сторона

В руководстве уже есть скилл, который распознаёт 23 паттерна GoF в кодовой базе: [`examples/skills/design-patterns/`](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/tree/7b858fce/examples/skills/design-patterns), описанный в [Пример 3: скилл Design Patterns Analyzer](../ultimate-guide.md#example-3-design-patterns-analyzer-skill). Применяйте его к коду, который создаёт агент, а эту страницу — к обвязке (harness), которая этот код порождает.

<a id="further-reading"></a>

## Дальнейшее чтение

Практические статьи и репозитории, которые освещают ту же тему под другими углами. Ни в одном из них нет сопоставления из этой страницы; связанные ссылки ведут к ближайшей карточке здесь.

<!-- BEGIN GENERATED: further-reading -->

- Addy Osmani, [Agent Harness Engineering](https://addyosmani.com/blog/agent-harness-engineering/): 19 апреля 2026 г. Каталог практик обвязки (harness): git как устойчивое состояние, сжатие контекста (compaction), скиллы с постепенным раскрытием, хуки как слой принуждения, разделение на планировщик, генератор и оценщик, а также превращение каждой ошибки агента в постоянное правило. Связано: [Сжатие контекста](#context-compaction), [Постепенное раскрытие](#progressive-disclosure), [Детерминированный шлюз](#deterministic-gate), [Evaluator-optimizer](#evaluator-optimizer), [Цикл цели](#goal-loop).
- Birgitta Böckeler (martinfowler.com), [Harness engineering for coding agent users](https://martinfowler.com/articles/harness-engineering.html): 2 апреля 2026 г. Ментальная модель направляющих правил прямого действия и обратных датчиков — каждый либо вычислительный, либо выводимый, — с человеком, управляющим циклом. Связано: [Детерминированный шлюз](#deterministic-gate), [Evaluator-optimizer](#evaluator-optimizer).
- Simon Willison, [Agentic Engineering Patterns](https://simonwillison.net/guides/agentic-engineering-patterns/): руководство с практическими паттернами для кодинг-агентов: под-агенты, красно-зелёный TDD, запуск тестов заранее, ручное тестирование и антипаттерны. Связано: [Изоляция контекста](#context-isolation), [Evaluator-optimizer](#evaluator-optimizer).
- Andrew Ng, [Agentic Design Patterns Part 1 (The Batch)](https://www.deeplearning.ai/the-batch/how-agents-can-improve-llm-performance/): март 2024 г. Четыре агентных паттерна проектирования, популяризовавшие сам термин: рефлексия, использование инструментов, планирование и многоагентное взаимодействие. Связано: [Evaluator-optimizer](#evaluator-optimizer), [Сначала план, потом исполнение](#plan-then-execute), [Оркестратор и рабочие агенты](#orchestrator-workers).
- Chip Huyen, [Agents](https://huyenchip.com/2025/01/07/agents.html): январь 2025 г. Использование инструментов, планирование и проверка плана, рефлексия, режимы отказов и оценка агентов. Связано: [Сначала план, потом исполнение](#plan-then-execute), [Evaluator-optimizer](#evaluator-optimizer).
- Lilian Weng, [LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/): июнь 2023 г. Разложение на планирование, память и использование инструментов, от которого отталкиваются большинство позднейших каталогов. Связано: [Сначала план, потом исполнение](#plan-then-execute), [Сжатие контекста](#context-compaction).
- DenisSergeevitch, [agents-best-practices](https://github.com/DenisSergeevitch/agents-best-practices): Agent Skill под лицензией MIT для проектирования и аудита обвязок (harness), построенный на одном правиле: модель предлагает действия, а обвязка проверяет их, авторизует, исполняет и записывает. Связано: [Детерминированный шлюз](#deterministic-gate), [Sidecar](#sidecar).
- gtzheng, [Awesome Agentic System Design](https://github.com/gtzheng/Awesome-Agentic-System-Design): читательский хаб под лицензией MIT по оркестрации, контексту и памяти, инструментам и протоколам, оценке и безопасности в продакшене. Связано: [Изоляция контекста](#context-isolation), [Сжатие контекста](#context-compaction).
- josephsenior, [Agentic-Design-Patterns](https://github.com/josephsenior/Agentic-Design-Patterns): под лицензией MIT; небольшие запускаемые реализации на Python паттернов рабочего процесса, таких как цепочка, маршрутизация, распараллеливание, рефлексия и планирование. Связано: [Pipes and Filters](#pipes-and-filters), [Content-Based Router](#content-based-router), [Scatter-Gather](#scatter-gather), [Evaluator-optimizer](#evaluator-optimizer).

<!-- END GENERATED: further-reading -->

<a id="sources"></a>

## Источники

Лицензии различаются. Тексты и диаграммы из источников без указанной лицензии цитируются и связываются ссылкой, но никогда не копируются. Несколько широко распространённых репозиториев, описывающих паттерны проектирования Claude Code, построены на утёкшем исходном коде; они исключены, и каждый механизм Claude Code на этой странице взят только из официальной документации.

<!-- BEGIN GENERATED: sources -->

**Сопоставления и каталоги**

- AgentPatterns.ai, [Classical SE Patterns as Agent Design Analogues](https://agentpatterns.ai/patterns/agent-design/classical-se-patterns-agent-analogues/)
- Esther Aznar, Ivan Garcia Villar, [Patrones GoF en agentes IA: el mapeo completo](https://aicodingpatterns.com/patterns/patrones-gof-patrones-agenticos-mapeo-completo/)
- Jia Huang, [Pattern Evolution: GoF, distributed, agent](https://kage-ai.com/research/pattern-evolution/)
- Roan Brasil, [Agents Integration Patterns](https://github.com/roanbrasil/agents-integration-patterns)
- James Davies, [GO4: A Pattern Language for LLM Engineering](https://github.com/jlldavies/go4-llm-design-patterns)
- Ashish Patel, [Agent Harness Engineering Patterns](https://github.com/ashishpatel26/agent-harness-engineering-pattern)
- Marco Nissen, [Agent Patterns Catalog](https://github.com/agentpatternscatalog/patterns)
- Nikola Balic and contributors, [Awesome Agentic Patterns](https://github.com/nibzard/awesome-agentic-patterns)
- DenisSergeevitch, [agents-best-practices](https://github.com/DenisSergeevitch/agents-best-practices)
- gtzheng, [Awesome Agentic System Design](https://github.com/gtzheng/Awesome-Agentic-System-Design)
- josephsenior, [Agentic-Design-Patterns](https://github.com/josephsenior/Agentic-Design-Patterns)

**Статьи**

- Jia Huang, Joey Tianyi Zhou, [A Two-Dimensional Framework for AI Agent Design Patterns: Cognitive Function and Execution Topology (arXiv 2605.13850)](https://arxiv.org/abs/2605.13850)
- Jia Huang, Bingsheng Ru, Bo Liang, Yuke Xiong, Haiyan Fan, Joey Tianyi Zhou, [Selecting and Composing Agent Design Patterns: Industrial Case Evidence and Controlled Reference-System Experiments (arXiv 2610.25629)](https://arxiv.org/abs/2610.25629)
- Vasundra Srinivasan, [A Methodology for Selecting and Composing Runtime Architecture Patterns for Production LLM Agents (arXiv 2605.20173)](https://arxiv.org/abs/2605.20173)
- Sarkar and Sarkar, [Survey of LLM Agent Communication with MCP: A Software Design Pattern Centric Review (arXiv 2506.05364)](https://arxiv.org/abs/2506.05364)
- Cemri et al., [Why Do Multi-Agent LLM Systems Fail? (arXiv 2503.13657)](https://arxiv.org/abs/2503.13657)
- Yubin Kim, Xin Liu (Google Research), [Towards a Science of Scaling Agent Systems (arXiv 2512.08296)](https://research.google/blog/towards-a-science-of-scaling-agent-systems-when-and-why-agent-systems-work/)

**Рекомендации поставщиков и статьи**

- Anthropic, [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- Anthropic, [Steering Claude Code: skills, hooks, rules, subagents and more](https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more)
- Lance Martin, [Agent design patterns](https://rlancemartin.github.io/2026/01/09/agent_design/)
- Addy Osmani, [Agent Harness Engineering](https://addyosmani.com/blog/agent-harness-engineering/)
- Birgitta Böckeler (martinfowler.com), [Harness engineering for coding agent users](https://martinfowler.com/articles/harness-engineering.html)
- Simon Willison, [Agentic Engineering Patterns](https://simonwillison.net/guides/agentic-engineering-patterns/)
- Andrew Ng, [Agentic Design Patterns Part 1 (The Batch)](https://www.deeplearning.ai/the-batch/how-agents-can-improve-llm-performance/)
- Chip Huyen, [Agents](https://huyenchip.com/2025/01/07/agents.html)
- Lilian Weng, [LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/)

**Доклады**

- Sandipan Bhaumik, [From Chaos to Choreography: Multi-Agent Orchestration Patterns That Actually Work](https://www.youtube.com/watch?v=2czYyrTzILg)
- Matt Pocock, [How to actually force Claude Code to use the right CLI (don't use CLAUDE.md)](https://www.youtube.com/watch?v=3CSi8QAoN-s)
- Colin (LangChain), [Dynamic Subagents: How to Run Parallel Agents Reliably in Deep Agents](https://www.youtube.com/watch?v=5AkdMangfNk)
- The Pragmatic Engineer, [Slow down to speed up: AI and software engineering](https://www.youtube.com/watch?v=5wks1W-auKY)
- Nishant Gupta, [Deterministic Infra for Non-Deterministic AI Agents](https://www.youtube.com/watch?v=APh1Vx0oLmQ)
- Archana Kamath and Tyler Gillam, [Preferences Over Benchmarks: Model Routing](https://www.youtube.com/watch?v=FvxY8oPoI8o)
- Tisha Chawla and Susheem Koul, [FinOps for AI Agents: Who Spent All the Tokens?](https://www.youtube.com/watch?v=GJX19pNhmSw)
- Pedro Rodrigues, [Skill Issue: How We Used AI to Make Agents Actually Good at Supabase](https://www.youtube.com/watch?v=GmAQKINjv1E)
- Cole Medin, [Stripe's Coding Agents Ship 1,300 PRs EVERY Week - Here's How They Do It](https://www.youtube.com/watch?v=NMWgXvm--to)
- Christian Tzolov and Dariusz Jędrzejczyk (Devoxx), [Unifying AI integration with Model Context Protocol](https://www.youtube.com/watch?v=PJOthBhLbao)
- Renato Guerra Cavalcanti (Devoxx), [Akka: an enterprise runtime for resilient agentic AI](https://www.youtube.com/watch?v=PrIh_9HomfI)
- Clément Escoffier and Mario Fusco (Devoxx), [From LLM orchestration to autonomous agents: Agentic AI patterns with LangChain4j](https://www.youtube.com/watch?v=SrFXsjeGc6Q)
- Mark Pollack, Christian Tzolov, Josh Long, James Ward (Devoxx), [Bootiful Spring AI](https://www.youtube.com/watch?v=Sw3PlFXfWj4)
- Thariq Shihipar, [Claude Agent SDK [Full Workshop]](https://www.youtube.com/watch?v=TqC1qOfiVcQ)
- Ishaan Sehgal, [The Log Is The Agent](https://www.youtube.com/watch?v=UPwGaM2MKHY)
- Matt Pocock, [I was an AI skeptic. Then I tried plan mode](https://www.youtube.com/watch?v=WNx-s-RxVxk)
- Louis-François Bouchard, Omar Solano and Samridhi Vaid (Towards AI), [Context Engineering in 2026](https://www.youtube.com/watch?v=WP3hjUXd918)
- Kevin Dubois and Mario Fusco (Devoxx), [Agentic AI Patterns](https://www.youtube.com/watch?v=X9baI7RBhqk)
- Frank Coyle, [Anthropic's CCA Exam as a Field-Guide for Agentic Engineering](https://www.youtube.com/watch?v=Z-c11pV_uvU)
- Hamza Tahir, [Your Agents Need a Save Button](https://www.youtube.com/watch?v=bZISsg7H7DA)
- Salman Munaf, [AI Agents Are Just Distributed Systems Now](https://www.youtube.com/watch?v=hD9-V56FNRI)
- Ash Prabaker and Andrew Wilson, [Anthropic Workshop: Build Agents That Run for Hours](https://www.youtube.com/watch?v=mR-WAvEPRwE)
- Cole Medin, [Watch This If Your Coding Agent is Ignoring Your Rules (You Need Hooks)](https://www.youtube.com/watch?v=msfMqW92Y8Q)
- Luke Alvoeiro, [The Multi-Agent Architecture That Actually Ships](https://www.youtube.com/watch?v=ow1we5PzK-o)
- Sachin Malhotra, [Give the Agent a Budget, Not a Token](https://www.youtube.com/watch?v=rbjWzZK2LU0)
- Goulven Le Dû (Doctolib), [Alfred le système Agentic AI de Doctolib au service des professionnels de santé](https://www.youtube.com/watch?v=uTM3fRgbUN0)
- Jonas Templestein, [Make your own event-sourced agent harness using stream processors](https://www.youtube.com/watch?v=vi-2nasppAg)

**Классические ссылки**

- Gregor Hohpe, Bobby Woolf, [Enterprise Integration Patterns](https://www.enterpriseintegrationpatterns.com/)
- Martin Fowler, [CircuitBreaker](https://martinfowler.com/bliki/CircuitBreaker.html)

**Документация Claude Code**

- Документация Claude Code, [Справочник по хукам](https://code.claude.com/docs/en/hooks)
- Документация Claude Code, [Автоматизация рабочих процессов с помощью хуков](https://code.claude.com/docs/en/hooks-guide)
- Документация Claude Code, [Разрешения](https://code.claude.com/docs/en/permissions)
- Документация Claude Code, [Режимы разрешений](https://code.claude.com/docs/en/permission-modes)
- Документация Claude Code, [Контрольные точки](https://code.claude.com/docs/en/checkpointing)
- Документация Claude Code, [Под-агенты](https://code.claude.com/docs/en/sub-agents)
- Документация Claude Code, [Команды агентов](https://code.claude.com/docs/en/agent-teams)
- Документация Claude Code, [Динамические рабочие процессы](https://code.claude.com/docs/en/workflows)
- Документация Claude Code, [Память (CLAUDE.md)](https://code.claude.com/docs/en/memory)
- Документация Claude Code, [Скиллы](https://code.claude.com/docs/en/skills)
- Документация Claude Code, [MCP](https://code.claude.com/docs/en/mcp)
- Документация Claude Code, [Справочник CLI](https://code.claude.com/docs/en/cli-reference)
- Документация Claude Code, [Программный запуск Claude Code](https://code.claude.com/docs/en/headless)
- Документация Claude Code, [Переменные окружения](https://code.claude.com/docs/en/env-vars)
- Документация Claude Code, [Настройка моделей](https://code.claude.com/docs/en/model-config)
- Документация Claude Code, [Справочник по инструментам](https://code.claude.com/docs/en/tools-reference)
- Документация Claude Code, [Worktrees](https://code.claude.com/docs/en/worktrees)
- Документация Claude Code, [Изоляция в песочнице](https://code.claude.com/docs/en/sandboxing)
- Документация Claude Code, [Сессии](https://code.claude.com/docs/en/sessions)
- Документация Claude Code, [Контекстное окно](https://code.claude.com/docs/en/context-window)
- Документация Claude Code, [Удержание Claude на пути к цели](https://code.claude.com/docs/en/goal)
- Документация Claude Code, [Безопасность](https://code.claude.com/docs/en/security)

<!-- END GENERATED: sources -->
