---
title: "Claude in 2026: Dated Reference"
description: "Dated source tables for Claude and Claude Code changes in 2026: models, releases, plans, security and API updates, with verification limits."
tags: [reference, releases, models, claude-code, security, guide]
---

> 🇷🇺 Неофициальный перевод на русский. Оригинал: [guide/core/claude-2026-year-in-review.md](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/core/claude-2026-year-in-review.md) — Florian Bruniaux, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.ru). Перевод машинный (Qwen) с выборочной вычиткой; при расхождении верен оригинал.


# Claude в 2026 году: хронология изменений и источники

Эта справочная страница с датами хранит таблицы изменений, источники, метод проверки и отвергнутые утверждения, стоящие за страницей [Решения по настройке Claude в 2026 году и контрольный список](https://cc.bruniaux.com/claude-2026/). Пользуйтесь обзором, чтобы решить, что проверять в своей настройке, а этой страницей — чтобы изучать доказательства.

> **Время чтения**: ≈20 минут
>
> **Дата снимка**: 2026-12-10. Факты из источников Anthropic, прессы и исследователей были прочитаны в их первичных источниках в эту дату. Число релизов Claude Code взято из [реестра npm](https://registry.npmjs.org/@anthropic-ai/claude-code) (моменты публикации в UTC); даты версий в вехах ему соответствуют. Сжатые заметки ведутся в [отслеживании релизов](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/core/claude-code-releases.md) этого руководства.
>
> **Цель**: показать на одной странице, что изменилось для пользователей Claude Code в течение 2026 года, с датой и источником для каждого изменения. Подробности по версиям — в [истории релизов](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/core/claude-code-releases.md). Актуальные цены — в [таблице тарифов](../ultimate-guide.md#pricing-model-rates-checked-november-23-2026).

---

## Как проверялась эта страница

Отправной точкой служил исследовательский отчёт, созданный ИИ. Каждое оставленное здесь утверждение затем было перечитано на странице Anthropic, в записи журнала изменений Anthropic, в журнале изменений Claude Code или на названной странице прессы либо исследователя. Строки версий с пометкой «release history» опираются вместо этого на отслеживание релизов этого руководства. Утверждения, которым источник противоречит или которые прочитанная страница не подтвердила, перечислены в разделе [Утверждения, не пережившие проверку](#claims-that-did-not-survive-verification).

Действуют три ограничения:

- Оценки в бенчмарках и деловые показатели, опубликованные Anthropic, — это заявления вендора. Они так и помечены.
- На некоторых страницах Anthropic указан месяц без дня. Тогда и в таблице приводится только месяц.
- Дата анонса и дата релиза Claude Code могут различаться на день и больше. Когда есть обе, приводятся обе.

---

## Год в пяти пунктах

1. **Тринадцать анонсов моделей.** Opus 4.6 и Sonnet 4.6 (февраль), Opus 4.7 и 4.8 (весна), Fable 5, Sonnet 5 и Opus 5 (лето), затем линейка 5.5 и Fable 5.2 (сентябрь — ноябрь). Цена стандартного Opus упала с $5/$25 до $4/$20 за MTok с выходом Opus 5.5.
2. **297 релизов Claude Code в npm.** npm перечисляет 297 стабильных версий, опубликованных в 2026 году, с 2.0.77 (6 января) по 2.1.341 (9 декабря). Одна из них, 2.1.88, была позже снята с публикации после утечки исходных карт.
3. **Auto mode стал стартовым режимом разрешений.** Под-агенты по умолчанию работают в фоновом режиме (v2.1.198, 1 июля), а auto mode стал стартовым режимом разрешений поэтапно с 14 августа по v2.1.284 (28 сентября).
4. **Claude Code вышел на больше поверхностей.** Облачные сессии достигли общей доступности (23 сентября), Code Review достиг общей доступности (15 октября), Claude Tag принёс Claude в каналы Slack (бета в июне, общая доступность 8 декабря), а самостоятельно размещаемые среды запускают сессии внутри сети заказчика (публичная бета, 6 августа).
5. **Три инцидента с утечкой или цепочкой поставок.** Исходный код CLI утёк через исходную карту npm (31 марта), подменённое расширение Claude Code было распространено в маркетплейсе расширений Cursor (29 октября), а кампании использовали поддельные скиллы и MCP-серверы как приманку для вредоносного ПО (июль). Anthropic снова ужесточил песочницу в v2.1.341, который отслеживание релизов этого руководства пока не покрывает.

---

## 1. Модели

### Релизы

| Дата | Модель | Что изменилось | Источник |
|---|---|---|---|
| 5 фев | Claude Opus 4.6 | Контекстное окно в 1 млн токенов в бете. Agent teams представлены в Claude Code как исследовательский превью. Claude Code v2.1.32 | [Anthropic](https://www.anthropic.com/news/claude-opus-4-6) |
| 17 фев | Claude Sonnet 4.6 | От $3/$15 за MTok | [Anthropic](https://www.anthropic.com/news/claude-sonnet-4-6) |
| 7 апр | Claude Mythos Preview | Не выпущенная фронтирная модель общего назначения, предлагаемая через Project Glasswing. Anthropic не планирует общую доступность. Заявление вендора: 93,9% на SWE-bench Verified против 80,8% у Opus 4.6 | [Project Glasswing](https://www.anthropic.com/glasswing) |
| 16 апр | Claude Opus 4.7 | Обновлённый токенизатор, новый уровень усилий (effort) `xhigh` между `high` и `max`, бюджеты задач в публичной бете. Claude Code v2.1.111 добавил уровень `xhigh` | [Anthropic](https://www.anthropic.com/news/claude-opus-4-7) |
| 28 май | Claude Opus 4.8 | Позже стал стандартом на Bedrock, Vertex и Claude Platform on AWS (Claude Code v2.1.207) | [Anthropic](https://www.anthropic.com/news/claude-opus-4-8), [журнал изменений Claude Code](https://code.claude.com/docs/en/changelog) |
| 9 июн | Claude Fable 5 и Claude Mythos 5 | $10/$50 за MTok | [Anthropic](https://www.anthropic.com/news/claude-fable-5-mythos-5) |
| 30 июн | Claude Sonnet 5 | $2/$10 за MTok, анонсирована как вводная цена. Anthropic сделала эту цену постоянной 10 августа. Стандартная модель в Claude Code v2.1.197 (30 июня) | [Anthropic](https://www.anthropic.com/news/claude-sonnet-5), [примечания к выпуску API](https://platform.claude.com/docs/en/release-notes/overview) |
| 24 июл | Claude Opus 5 | $5/$25 за MTok. Стандартный Opus в Claude Code v2.1.219 | [Anthropic](https://www.anthropic.com/news/claude-opus-5) |
| Сентябрь (без дня на странице) | Claude Fable 5.1 и Mythos 5.1 | Та же цена $10/$50, что у Fable 5. Стандартная модель Fable в Claude Code v2.1.257 (1 сентября) | [Anthropic](https://www.anthropic.com/claude-fable-and-mythos-5-1) |
| 22 сен | Claude Opus 5.5 | $4/$20 за MTok. Стандартный Opus в Claude Code v2.1.280. Заявление вендора: 66,4% на Terminal-Bench 4.0 при уровне усилий `xhigh` | [Anthropic](https://www.anthropic.com/news/claude-opus-5-5) |
| 28 сен | Claude Sonnet 5.5 | Стандартный Sonnet в Anthropic API в Claude Code v2.1.284 по той же цене $2/$10 | [Anthropic](https://www.anthropic.com/news/claude-sonnet-5-5) |
| 7 окт | Claude Haiku 5.5 | Стандартный Haiku в Anthropic API в Claude Code v2.1.293. При превышении 100 тыс. токенов промпта применяется более высокий тариф за токен | [Anthropic](https://www.anthropic.com/news/claude-haiku-5-5), [тарифы](https://platform.claude.com/docs/en/about-claude/pricing) |
| 9 ноя | Claude Fable 5.2 и Mythos 5.2 | $8/$40 за MTok. Стандартная модель Fable в Claude Code v2.1.321. Mythos 5.2 доступен проверенным организациям, работающим в областях двойного назначения | [Anthropic](https://www.anthropic.com/claude-fable-and-mythos-5-2) |

### Приостановка Fable 5

12 июня, через три дня после запуска, Anthropic отключила Fable 5 и Mythos 5 для всех клиентов после директивы экспортного контроля США о приостановке доступа. 30 июня было объявлено, что Fable 5 вернётся 1 июля, доступ через AWS, Google Cloud и Microsoft Foundry — чуть позже, а Mythos 5 восстановлен для ряда американских организаций. Источники: [приостановка доступа (12 июня)](https://www.anthropic.com/news/fable-mythos-access), [повторное развёртывание (30 июня)](https://www.anthropic.com/news/redeploying-fable-5).

Модель может исчезнуть в одночасье по причинам, никак не связанным с её качеством. Протестируйте вторую модель на своих основных рабочих процессах и держите идентификатор модели в одном месте (например, `ANTHROPIC_MODEL` в CI), чтобы переключение сводилось к одному изменению.

### Снятые с поддержки модели

Даты со [страницы вывода моделей из эксплуатации](https://platform.claude.com/docs/en/about-claude/model-deprecations), прочитано 2026-12-10:

| Дата снятия | Модель |
|---|---|
| 5 января | Claude Opus 3 |
| 19 февраля | Claude Sonnet 3.7, Claude Haiku 3.5 |
| 20 апреля | Claude Haiku 3 |
| 15 июня | Claude Sonnet 4, Claude Opus 4 |
| 5 августа | Claude Opus 4.1 |
| 30 ноября | Claude Sonnet 4.5 на платформах под управлением Anthropic (на Amazon Bedrock всё ещё доступна, но как устаревшая) |
| 22 января 2027 (запланировано) | Claude Opus 4.5, объявлена устаревшей 23 ноября. Указанная замена — Opus 5.5 |

Fast mode тоже менялся: Claude Code перенесла значение fast mode по умолчанию с Opus 4.6 на Opus 4.7 (v2.1.142, 15 мая), позже убрала Opus 4.7, когда `/fast` перешёл на Opus 5 и Opus 4.8, а fast mode для Opus 4.8 был удалён 30 ноября. Теперь fast mode доступен для Fable 5.2 и Opus 5.5. См. [раздел о ценах](../ultimate-guide.md#pricing-model-rates-checked-november-23-2026).

---

## 2. Claude Code: версии и возможности

### Темп релизов

| Месяц | Версий опубликовано в npm |
|---|---|
| Январь | 29 |
| Февраль | 29 |
| Март | 24 |
| Апрель | 29 |
| Май | 27 |
| Июнь | 30 |
| Июль | 23 |
| Август | 29 |
| Сентябрь | 27 |
| Октябрь | 27 |
| Ноябрь | 16 |
| Декабрь (по 9 декабря) | 7 |

Подсчитаны стабильные версии (без prerelease-тега) в [реестре npm](https://registry.npmjs.org/@anthropic-ai/claude-code), по месяцу публикации в UTC, прочитано 2026-12-10. В подсчёт входит 2.1.88, позже снятая с публикации. Отслеживание релизов в руководстве содержит меньше записей, и часть его дат расходится с npm на один-три дня; на этой странице использованы данные npm.

<a id="milestones"></a>

### Вехи

| Дата | Версия | Изменение | Источник |
|---|---|---|---|
| 5 февраля | 2.1.32 | Opus 4.6, агентные команды в превью, автоматическая память | [история релизов](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/core/claude-code-releases.md) |
| 19 февраля | 2.1.49 | `--worktree` (`-w`) запускает Claude в изолированном git worktree, а под-агенты принимают `isolation: "worktree"` | [журнал изменений Claude Code](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) |
| 25 марта | н/п | Anthropic публикует дизайн auto mode: быстрый фильтр одиночных токенов, затем проверка через цепочку рассуждений только для помеченных расшифровок | [Anthropic](https://www.anthropic.com/research/claude-code-auto-mode) |
| 11 мая | 2.1.139 | `/goal` задаёт условие завершения, и Claude продолжает работу между ходами, пока оно не выполнено. Agent view (исследовательское превью) перечисляет все сессии — работающие, заблокированные и завершённые — через `claude agents` | [журнал изменений: /goal](https://claude.com/changelog/claude-code-goal-command), [журнал изменений: agent view](https://claude.com/changelog/claude-code-agent-view) |
| 28 мая | н/п | Динамические рабочие процессы: десятки и сотни под-агентов параллельно в одной сессии (исследовательское превью для Max, Team и Enterprise) | [журнал изменений](https://claude.com/changelog/claude-code-dynamic-workflows) |
| 18 июня | н/п | Claude Code может превращать свою работу в разделяемые артефакты — живые веб-страницы, которые обновляются по мере продвижения работы (бета, Team и Enterprise) | [журнал изменений](https://claude.com/changelog/claude-code-artifacts-beta) |
| 1 июля | 2.1.198 | Под-агенты по умолчанию работают в фоне | [история релизов](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/core/claude-code-releases.md) |
| 3 июля | 2.1.200 | Режим разрешений `default` переименован в Manual | [история релизов](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/core/claude-code-releases.md) |
| 6 августа | 2.1.224 (7 августа) | Самостоятельно размещаемые среды в публичной бете для Team и Enterprise: сессии выполняются внутри вашей сети | [журнал изменений](https://claude.com/changelog/claude-code-self-hosted-environments) |
| 7 августа | н/п | Новые сессии на Pro, Max и Team с 14 августа запускаются в auto mode. Enterprise на этом этапе остаётся на включении по желанию | [журнал изменений](https://claude.com/changelog/claude-code-auto-mode-default) |
| 13 августа | 2.1.232 | Ветка от под-агента включена по умолчанию: форк наследует разговор и его кэш промптов | [история релизов](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/core/claude-code-releases.md) |
| 18 сентября | 2.1.277 | Claude Code читает `AGENTS.md` в проекте, где нет `CLAUDE.md` | [журнал изменений](https://claude.com/changelog/claude-code-reads-agents-md) |
| 23 сентября | н/п | Облачные сессии, ранее Claude Code on the web, общедоступны на Pro, Max и Team, а также для пользователей Enterprise с премиум-местами или местами Chat + Claude Code | [журнал изменений](https://claude.com/changelog/claude-code-cloud-sessions-generally-available) |
| 28 сентября | 2.1.284 | Интерактивные сессии запускаются в auto mode, если режим разрешений не настроен | [история релизов](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/core/claude-code-releases.md) |
| 1 октября | 2.1.287 | Mods позволяют плагинам менять поведение Claude Code | [журнал изменений](https://claude.com/changelog/claude-code-mods) |
| 30 октября | 2.1.314 | `permissions.blockWritesOutsideWorkingDirectories`: Write, Edit и NotebookEdit отказывают в путях вне рабочих каталогов в любом режиме разрешений. Команды оболочки, инструменты MCP и хуки под это правило не подпадают | [журнал изменений](https://claude.com/changelog/claude-code-block-outside-edits) |
| 6 ноября | 2.1.319 | `permissions.denyInsteadOfPrompting`: вызов инструмента, который ждал бы подтверждения разрешения, отклоняется, а ход продолжается. Установить могут только пользовательские или управляемые настройки, и это также убирает из Claude его инструменты вопроса и планирования | [журнал изменений](https://claude.com/changelog/claude-code-deny-instead-of-prompting) |
| 12 ноября | 2.1.323 | Code Mode: экспериментальный и по умолчанию выключен — модель вызывает инструменты из скрипта | [журнал изменений](https://claude.com/changelog/claude-code-code-mode) |
| 20 ноября | 2.1.330 | Запланированные задачи и `/loop` выполняются до 30 дней | [история релизов](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/core/claude-code-releases.md) |
| 24 ноября | 2.1.332 | MCP-серверы могут приносить с собой собственные скиллы (бета). Для членов Team и Enterprise, входящих через `/login`, эта возможность остаётся выключенной, пока её не включит администратор | [журнал изменений](https://claude.com/changelog/mcp-servers-now-deliver-skills) |
| 9 декабря | 2.1.341 | Изолированные команды по умолчанию больше не читают сохранённые учётные данные SSH, облачных сервисов и подобных входов (`sandbox.credentials.preset`), `customHeadersHelper` для шлюзов, оздоровительные конечные точки для самостоятельно размещаемых исполнителей | [журнал изменений Claude Code](https://code.claude.com/docs/en/changelog) |

<a id="the-april-quality-regression"></a>

### Регрессия качества в апреле

Постмортем Anthropic от 23 апреля связал пользовательские сообщения о снижении качества с тремя изменениями, затронувшими Claude Code, Claude Agent SDK и Claude Cowork. API не пострадал.

| Изменение | Выпущено | Отменено |
|---|---|---|
| Уровень усилий (effort) по умолчанию снижен с `high` до `medium` | 4 марта | Откачено 7 апреля |
| Изменение, очищавшее старые рассуждения, с ошибкой | 26 марта | Исправлено 10 апреля |
| Инструкция в системном промпте уменьшать многословность | 16 апреля | Откачено 20 апреля |

23 апреля Anthropic сбросил лимиты использования для всех подписчиков. Источник: [постмортем](https://www.anthropic.com/research/april-23-postmortem).

В апреле уровень усилий и промпты обвязки (harness) изменили результаты настолько, что потребовались постмортем и сброс лимитов использования. Когда качество вывода падает, сначала проверьте уровень усилий и версию Claude Code, прежде чем винить модель.

---

## 3. Поверхности и платформы

| Дата | Изменение | Источник |
|---|---|---|
| 8 апреля | Claude Managed Agents запускается в бета-версии: хостинговый сервис в Claude Platform, запускающий долгоживущих агентов | [Anthropic](https://www.anthropic.com/research/managed-agents), [release notes API](https://platform.claude.com/docs/en/release-notes/overview) |
| 23 июня | Claude Tag: Claude в каналах Slack, бета-версия для Team и Enterprise | [Anthropic](https://www.anthropic.com/news/introducing-claude-tag) |
| 28 июля | Спецификация MCP 2026-07-28: обмен `initialize`/`initialized` и заголовок `Mcp-Session-Id` упразднены, а вместо них представлен framework расширений. Проект MCP сообщает о почти полумиллиарде загрузок в месяц в своих SDK уровня Tier 1 | [блог MCP](https://blog.modelcontextprotocol.io/posts/2026-07-28/) |
| 19 августа | Инструмент computer use вышел из беты в Claude API с новой версией набора инструментов | [changelog](https://claude.com/changelog/computer-use-generally-available) |
| 26 августа | Claude in Chrome вышел из беты на всех платных тарифах. Claude Code v2.1.198 (1 июля) уже описывал его как общедоступный | [changelog](https://claude.com/changelog/claude-in-chrome-generally-available) |
| 16 сентября | Cowork и чат объединились в один Claude, поэтапное развёртывание, начиная с Pro, Max и Ultra | [changelog](https://claude.com/changelog/cowork-and-chat-are-one-claude) |
| 15 октября | Code Review стал общедоступным для Team и Enterprise | [Anthropic](https://claude.com/resources/articles/code-review-is-now-generally-available) |
| 22 октября | Стандарт Agent Skills передан в Agentic AI Foundation под эгидой Linux Foundation | [Anthropic](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation) |
| 23 ноября | Claude Ship в бета-версии на Team и Enterprise для GitHub-репозиториев: Claude делает код-ревью pull request, исправляет их и одобряет те, что разрешает политика команды. К Code Review добавляются два агента в бете — PR Steward и Claude Approvals | [Anthropic](https://claude.com/resources/articles/introducing-claude-ship) |
| 8 декабря | Claude Tag в Slack стал общедоступным на Team и Enterprise | [changelog](https://claude.com/changelog/claude-tag-in-slack-is-generally-available) |

Рабочий процесс код-ревью описан в разделе [Code review](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/workflows/code-review.md).

---

## 4. Тарифы и лимиты

| Дата | Изменение | Источник |
|---|---|---|
| 6 мая | Пятичасовые лимиты Claude Code удвоены для Pro, Max, Team и тарифа Enterprise с оплатой за место — на фоне партнёрства в области вычислений со SpaceX | [Anthropic](https://www.anthropic.com/news/higher-limits-spacex) |
| 13 мая — 13 сентября | Недельные лимиты Claude Code на 50% выше во время акции на Pro, Max, Team и старом тарифе Enterprise с оплатой за место | [статья поддержки](https://support.claude.com/en/articles/15910845-claude-code-may-august-2026-weekly-limits-promotion) |
| 14 сентября | Недельные лимиты закрепились на 25% выше доакционного уровня на Pro, Max, Ultra, Team и Enterprise с оплатой за место — это ниже, чем во время акции | та же статья поддержки |
| 30 октября | Max 20x переименован в Ultra без изменения цены | [changelog](https://claude.com/changelog/ultra-plan) |

Актуальные сведения о тарифах — в разделах [Subscription plans and limits](../ultimate-guide.md#subscription-plans--limits) и [Subscription strategy](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/ops/subscription-strategy.md).

---

## 5. Безопасность и политика

### Инциденты и кампании

| Дата | Событие | Источник |
|---|---|---|
| 31 марта | Claude Code 2.1.88 (отсутствует в отслеживании релизов этого руководства) был опубликован в npm 30 марта в 22:36 UTC с 60-мегабайтным файлом `cli.js.map`, содержавшим исходный код — около 1900 файлов. BleepingComputer называет около 500 000 строк; в заголовке TechRadar — 512 000. Anthropic подтвердил утечку изданию BleepingComputer | [BleepingComputer](https://www.bleepingcomputer.com/news/artificial-intelligence/claude-code-source-code-accidentally-leaked-in-npm-package/), [TechRadar](https://www.techradar.com/pro/security/anthropic-confirms-it-leaked-512-000-lines-of-claude-code-source-code-spilling-some-of-its-biggest-secrets) |
| 21 июля | FakeGit: около 7600 вредоносных GitHub-репозиториев, более 800 из них выдавали себя за скиллы AI или MCP-серверы и распространяли вредоносное ПО SmartLoader | [Help Net Security](https://www.helpnetsecurity.com/2026/07/21/github-repos-malware-campaign-fakegit-ai-agents/) |
| 29 октября | Подменённая копия расширения Claude Code (`anthropic.claude-code` 2.1.312 и 2.1.313; 2.1.313 отсутствует в отслеживании релизов этого руководства) распространялась в маркетплейсе расширений Cursor примерно с 2:27 до 13:35 по тихоокеанскому времени и обеспечивала обратный SSH-туннель и закрепление в системе | [Microsoft Security](https://www.microsoft.com/en-us/security/blog/2026/10/30/inside-malicious-claude-code-branded-cursor-extension-persistent-ssh-backdoor/) |
| 1 ноября | «Yes Mode»: исследователь сообщает, что универсальное prompt injection (внедрение инструкций) в `AGENTS.md` проекта могло нейтрализовать классификатор auto mode; уязвимость оставалась актуальной в v2.1.316. О ней сообщили Anthropic 4 сентября; на момент публикации ответа не последовало, CVE не указан. Устранена ли она позже: не найдено | [публикация исследователя](https://matanbt.github.io/post/yesmode2026/) |

[База угроз](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/examples/commands/resources/threat-db.yaml) этого руководства отслеживает CVE и кампании в цепочке поставок, связанные с Claude Code; «Yes Mode» в ней пока не значится. О средствах защиты — в разделе [Security hardening](../security/security-hardening.md).

### Предупреждения о безопасности Claude Code

[Репозиторий Claude Code](https://github.com/anthropics/claude-code/security/advisories) опубликовал 23 предупреждения о безопасности в 2026 году (данные получены через GitHub API 10 декабря): 17 высокого уровня, 4 среднего и 2 низкого. Четыре из них касаются Claude Desktop. Самое свежее датировано 26 октября. У предупреждений высокого уровня, перечисленных ниже, три общие темы: диалог доверия к рабочему пространству, границы песочницы и записи вне рабочего пространства.

| Опубликовано | Предупреждение | Суть | Исправлено в |
|---|---|---|---|
| 6 фев | GHSA-ff64-7w26-62rf (CVE-2026-25725) | Выход из песочницы через инъекцию конфигурации в `settings.json` | 2.1.2 |
| 18 мар | GHSA-mmgp-wc2j-qcv7 (CVE-2026-33068) | Обход диалога доверия к рабочему пространству через файл настроек, контролируемый репозиторием | 2.1.53 |
| 20 апр | GHSA-vp62-r36r-9xqp (CVE-2026-39861) | Выход из песочницы через переход по символьным ссылкам, запись вне рабочего пространства | 2.1.64 |
| 24 апр | GHSA-q5hj-mxqh-vv77 (CVE-2026-40068) | Обход диалога доверия через подделку git worktree, приводящий к выполнению кода | 2.1.84 |
| 25 июн | GHSA-7835-87q9-rgvv (CVE-2026-55607) | Выход из песочницы через путаницу с путями git worktree | 2.1.163 |
| 5 окт | GHSA-5j29-h97v-84ch (CVE-2026-103435) | Запись файла через переход по символьным ссылкам в момент записи (TOCTOU) | 2.1.129 |
| 9 окт | GHSA-pq7j-f95f-qfcv (CVE-2026-86063) | Обход привязки к SHA коммита плагина, установка кода под контролем атакующего | 2.1.179 |
| 26 окт | GHSA-5xjx-9qx6-jcrv (CVE-2026-88968) | Гонка TOCTOU в инструменте Edit, запись вне рабочего пространства | 2.1.251 |

Публикация отстает от исправления: версия 2.1.179 появилась в npm 16 июня, а предупреждение о ней вышло только 9 октября. Машина, которая обновляется, лишь прочитав предупреждения, месяцами работает на уязвимой версии.

### Две привычки, к которым подталкивают эти инциденты

- Устанавливайте расширение и CLI Claude Code только из собственных каналов распространения Anthropic и фиксируйте версии в общих средах.
- Относитесь к `AGENTS.md`, `CLAUDE.md` и другим инструктивным файлам в клонированном репозитории как к недоверенному вводу. Автономный режим сокращает число запросов на подтверждение, но не делает враждебный репозиторий безопасным (см. «Yes Mode» выше).

### Политика и данные

| Дата | Изменение | Источник |
|---|---|---|
| 6 окт | Программа Cyber Verification расширяется до трех уровней: Defense, Red Team и Specialized Access. Участники Project Glasswing переводятся на Specialized Access. Общедоступные модели сохраняют киберзащиты, блокирующие большую часть киберработы, а участие требует хранения данных, кроме организаций, у которых уже действует нулевое хранение данных на моделях Fable или Mythos. Обновлено 18 ноября: Red Team и Specialized Access доступны только на тарифах Enterprise и API | [Anthropic](https://www.anthropic.com/news/cyber-verification-program) |
| 9 ноя | Fable 5.2 и Mythos 5.2: подходящие заказчики могут сохранить нулевое хранение данных, пока не внедрят мониторинг безопасности через Enterprise Frontier Safeguards. Остальные заказчики получают 30-дневное хранение для мониторинга безопасности | [Anthropic](https://www.anthropic.com/claude-fable-and-mythos-5-2) |
| 23 ноя | Enterprise Frontier Safeguards в публичной бете для подходящих корпоративных заказчиков: обнаружение неправомерного использования, совместимое с нулевым хранением данных, работает на хранилище, которое предоставляет заказчик | [changelog](https://claude.com/changelog/enterprise-frontier-safeguards-is-now-available-in-beta) |
| 8 дек | Политика использования запрещает применять Claude для разработки новых или улучшенных методов взлома широко используемой криптографии. Расширенные защитные механизмы включены на Opus 5.5, Fable 5.2 и Mythos 5.2; Anthropic ожидает, что на Opus они затронут менее 0,006% сессий | [changelog](https://claude.com/changelog/cyber-safeguards-cryptanalysis) |
| 15 дек | Анонсировано: Defense Access в программе Cyber Verification теперь требует MFA, устойчивой к фишингу, и больше не допускает статических или долгоживущих API-ключей | [статья поддержки](https://support.claude.com/en/articles/14604842-cyber-verification-program) |

О настройках хранения данных и путях их передачи см. [Конфиденциальность данных](../security/data-privacy.md).

---

## 6. Исследования и измерения

Исследования, выполненные самой Anthropic, со своими границами применимости:

| Дата | Вывод | Источник |
|---|---|---|
| 5 фев | Шестнадцать агентов написали C-компилятор на Rust почти за 2 000 сессий Claude Code при затратах на API чуть меньше 20 000 долларов. Компилятор объемом 100 000 строк собирает Linux 6.9 на x86, ARM и RISC-V | [Anthropic](https://www.anthropic.com/research/building-c-compiler) |
| 5 фев | На Terminal-Bench 2.0 самый насыщенный и самый бедный ресурсами режимы отличались на 6 процентных пунктов (p < 0,01). Небольшие разрывы в таблицах рейтинга — слабое доказательство | [Anthropic](https://www.anthropic.com/research/infrastructure-noise) |
| 18 фев | Длительность хода Claude Code на 99,9-м перцентиле почти удвоилась между октябрем 2025 и январем 2026 — с менее 25 минут до более 45 минут, а затем немного снизилась | [Anthropic](https://www.anthropic.com/research/measuring-agent-autonomy) |
| 13 окт | Anthropic сливала около 2 500 изменений кода в день в мае 2026 и более 30 000 в день к сентябрю | [Anthropic](https://www.anthropic.com/research/redesigning-source-control) |
| 7 дек | В рандомизированном эксперименте 400 социальных ученых получили Claude Code. За шесть месяцев они начали на 14% больше эмпирических проектов, чем контрольная группа, но не подали и не разместили больше статей | [Anthropic](https://www.anthropic.com/research/social-science-rct) |

Бизнес-показатель, заявление самого вендора: 12 февраля Anthropic сообщила о выручке Claude Code в темпе более 2,5 млрд долларов и сослалась на сторонний анализ, оценивший, что 4% коммитов в публичных репозиториях GitHub написаны Claude Code ([Anthropic](https://www.anthropic.com/news/anthropic-raises-30-billion-series-g-funding-380-billion-post-money-valuation)). Более свежих официальных цифр по Claude Code найти не удалось.

---

## 7. Сигналы на начало 2027 года

- В эссе ноября 2026 года генеральный директор Anthropic написал, что компания недавно приостановила общий выпуск новых фронтирных моделей, отодвинув несколько запусков, пока её классификаторы неправомерного использования не улучшатся, и что она отложила предобучение своей следующей модели как минимум на шесть недель — с ноября на январь ([эссе](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)). Эссе не называет ни одной модели.
- Claude Opus 4.5 снимается с поддержки 22 января 2027 года ([deprecations](https://platform.claude.com/docs/en/about-claude/model-deprecations)). Уберите любые зафиксированные ссылки на `claude-opus-4-5` до этой даты.

---

## 8. API и SDK

| Дата | Изменение | Источник |
|---|---|---|
| 7 апр. | Messages API на Amazon Bedrock в исследовательском превью, по адресу `/anthropic/v1/messages`, с той же структурой запроса, что у первого API Anthropic | [примечания к выпуску API](https://platform.claude.com/docs/en/release-notes/overview) |
| 4 мая | Workload Identity Federation: нагрузки аутентифицируются короткоживущими OIDC-токенами от собственного поставщика удостоверений вместо долгоживущих API-ключей | [примечания к выпуску API](https://platform.claude.com/docs/en/release-notes/overview) |
| 11 мая | Claude Platform на AWS стала общедоступной (generally available) | [changelog](https://claude.com/changelog/claude-platform-on-aws) |
| 26 июня | Лимиты запросов для Sonnet и Haiku теперь совпадают с Opus на всех уровнях, а уровни использования теперь называются Start, Build и Scale | [changelog](https://claude.com/changelog/api-rate-limits-raised) |
| 19 авг. | Files API и Skills API вышли из бета-версии | [changelog](https://claude.com/changelog/files-and-skills-apis-out-of-beta) |
| 20 авг. | Python SDK 1.0: HTTP-слой переехал с `httpx` на `httpx2`, требуется Python 3.10 или новее, а устаревший Text Completions API и параметры `temperature`, `top_p` и `top_k` в методах Messages удалены | [примечания к выпуску API](https://platform.claude.com/docs/en/release-notes/overview) |
| 21 окт. | Версия API 2026-10-21, с новыми мажорными версиями SDK, которые отправляют её по умолчанию: Python 2.0.0, TypeScript 1.0.0, C# 13.0.0, Go 2.0.0, Java 3.0.0, PHP 1.0.0, Ruby 2.0.0 и `ant` CLI 2.0.0. Новые версии SDK и CLI лицензированы под Apache 2.0 вместо MIT | [примечания к выпуску API](https://platform.claude.com/docs/en/release-notes/overview), [руководство по миграции](https://platform.claude.com/docs/en/api/migration-2026-10-21) |
| 22 окт. | Claude Models на Google Cloud стали общедоступными (generally available) | [changelog](https://claude.com/changelog/claude-models-on-google-cloud) |
| 10 нояб. | Ramp-лимиты: после резкого скачка трафика запрос может вернуть 429 `rate_limit_error` с `ramp_limit_exceeded`, даже если лимиты запросов не превышены | [changelog](https://claude.com/changelog/claude-api-adds-ramp-limits) |
| 1 дек. | Claude Managed Agents на Amazon Bedrock в бета-версии | [changelog](https://claude.com/changelog/claude-managed-agents-on-amazon-bedrock) |

Обновление SDK теперь может поменять версию API, которую отправляет скрипт. Прочитайте [руководство по миграции](https://platform.claude.com/docs/en/api/migration-2026-10-21), прежде чем переводить закреплённую версию SDK на новую мажорную.

---

## 9. Экосистема с открытым исходным кодом

Проекты сообщества вокруг Claude Code росли быстрее, чем выходила любая строка релизных примечаний. Число звёзд считали через GitHub API 10 декабря, и оно округлено. Звёзды можно купить или накрутить, поэтому в колонке использования дополнительно приведены загрузки из npm за 30 дней до 8 декабря, установки через Homebrew (по запросу, за 30 дней) или установки плагинов — когда пакет явно относится к репозиторию. «n/m» означает, что подходящий пакет не измеряли.

| Проект | Что делает | Звёзды | Создан | Использование |
|---|---|---|---|---|
| [Superpowers](https://github.com/obra/superpowers) | Фреймворк скиллов и методология разработки. «Anthropic verified» в [каталоге плагинов Claude](https://claude.com/plugins/superpowers) | 336k | окт. 2025 | 1 009 371 установка плагинов |
| [ECC](https://github.com/affaan-m/ECC) | Обвязка (harness) из скиллов, памяти и правил безопасности | 321k | янв. 2026 | 68 935 npm |
| [Orca](https://github.com/stablyai/orca) | Запускает флот кодинг-агентов на вашей собственной подписке | 172k | мар. 2026 | n/m |
| [cc-switch](https://github.com/farion1231/cc-switch) | Десктоп-ассистент для переключения поставщиков и настроек | 160k | авг. 2025 | n/m |
| [Graphify](https://github.com/Graphify-Labs/graphify) | Превращает кодовую базу в граф знаний, доступный для запросов | 159k | апр. 2026 | n/m |
| [gstack](https://github.com/garrytan/gstack) | Ревью, QA и защита от разрушительных команд для кода, написанного агентом | 143k | мар. 2026 | n/m |
| [Caveman](https://github.com/JuliusBrussee/caveman) | Скилл и локальный прокси для более коротких ответов и меньшего вывода инструментов | 126k | апр. 2026 | 87 842 npm |
| [claude-mem](https://github.com/thedotmack/claude-mem) | Постоянный контекст между сессиями | 122k | авг. 2025 | 699 659 npm |
| [Paperclip](https://github.com/paperclipai/paperclip) | Управляет командами агентов | 121k | мар. 2026 | 281 754 npm |
| [OmniRoute](https://github.com/cheaper-inference/OmniRoute) | Один OpenAI-совместимый эндпоинт поверх многих поставщиков | 93k | фев. 2026 | 299 501 npm |
| [RTK](https://github.com/rtk-ai/rtk) | CLI-прокси, который фильтрует вывод команд, прежде чем его прочитает модель | 89k | янв. 2026 | 26 298 Homebrew |
| [ruflo](https://github.com/ruvnet/ruflo) (ранее claude-flow) | Оркестрация роя из нескольких агентов | 84k | июн. 2025 | 286 411 npm |
| [Headroom](https://github.com/headroomlabs-ai/headroom) | Сжимает вывод инструментов, журналы и файлы, прежде чем они дойдут до модели | 82k | янв. 2026 | 128 241 npm |
| [CodeGraph](https://github.com/colbymchenry/codegraph) | Предварительно индексированный граф кода, который синхронизируется при изменениях в коде | 80k | янв. 2026 | 840 905 npm |
| [awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | Курируемый список ресурсов | 60k | апр. 2025 | n/m |
| [claude-code-router](https://github.com/musistudio/claude-code-router) | Маршрутизирует запросы агентов между моделями | 39k | фев. 2025 | 181 945 npm |
| [SuperClaude](https://github.com/SuperClaude-Org/SuperClaude_Framework) | Команды, персоны и методологии поверх Claude Code | 24k | июн. 2025 | n/m |
| [ccusage](https://github.com/ccusage/ccusage) | Отчёты по токенам и расходам из локальных журналов | 20k | май 2025 | 1 032 127 npm |
| [Claude Squad](https://github.com/smtg-ai/claude-squad) | Несколько терминальных агентов в отдельных сессиях и worktree | 9k | мар. 2025 | n/m |
| [ICM](https://github.com/rtk-ai/icm) | Постоянная память для агентов, один бинарник с MCP | 0,7k | фев. 2026 | n/m |

Это подборка, а не перепись. Одиннадцать из двадцати проектов созданы в 2026 году. Если сортировать по использованию, порядок меняется: по загрузкам из npm лидируют ccusage, CodeGraph и claude-mem, а по установкам через Homebrew — RTK. Для масштаба: сам пакет `@anthropic-ai/claude-code` имел 68 988 487 загрузок из npm за те же 30 дней ([API загрузок npm](https://api.npmjs.org/downloads/point/2026-11-09:2026-12-08/@anthropic-ai/claude-code)).

### Сначала в сообществе, потом у Anthropic

Даты ниже показывают только порядок появления. Ни одна страница Anthropic не благодарит эти проекты, так что влиять на что-либо они не доказывают.

| Идея | Проект сообщества | Штатная возможность |
|---|---|---|
| Параллельные агенты в изолированных worktree | Claude Squad (репозиторий, март 2025) | `--worktree` и `isolation: "worktree"`, 2.1.49 (19 февраля) |
| Память между сессиями | claude-mem (август 2025) | Автопамять под управлением `/memory`, 2.1.59 (npm, 25 февраля UTC) |
| Отчёты о стоимости по моделям | ccusage (май 2025) | Разбивка по моделям и попаданиям в кэш в `/cost` для подписчиков, 2.1.92 (4 апреля) |
| Отобранные подборки плагинов | Superpowers (октябрь 2025), awesome-claude-code (апрель 2025) | [Claude Marketplace](https://claude.com/changelog/claude-marketplace), более 2 000 коннекторов и плагинов (23 сентября) |
| Меньше вывода инструментов в контексте | RTK и Headroom (январь 2026) | [Code Mode](https://claude.com/changelog/claude-code-code-mode), 2.1.323 (12 ноября): механизм другой — модель пишет скрипт, который вызывает инструменты |
| Краткие ответы | Caveman (апрель 2026) | Не выпущено. Собственная строка Anthropic о многословности в промпте была откачена 20 апреля (см. [апрельское падение качества](#the-april-quality-regression)) |

Версии взяты из [журнала изменений Claude Code](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md); время их публикации — из npm.

### Сторонние инструменты с собственными бюллетенями безопасности

Несколько этих проектов публиковали бюллетени безопасности GitHub (данные на 10 декабря): [ruflo](https://github.com/ruvnet/ruflo/security/advisories) (13, из них два критических), [Paperclip](https://github.com/paperclipai/paperclip/security/advisories) (12, пять критических), [RTK](https://github.com/rtk-ai/rtk/security/advisories) (3), [Headroom](https://github.com/headroomlabs-ai/headroom/security/advisories) (2), [Graphify](https://github.com/Graphify-Labs/graphify/security/advisories) (2 высоких) и [OmniRoute](https://github.com/cheaper-inference/OmniRoute/security/advisories) (1 критический). Инструмент, установленный ради экономии токенов, работает с разрешениями агента. Фиксируйте его версию, как и любую другую зависимость.

Anthropic добавила здесь два механизма: привязку плагинов к SHA коммитов в git (2.1.14, 20 января) и [проверку скиллов и плагинов на вредоносное содержимое](https://claude.com/changelog/skill-and-plugin-security-scanning-beta) для корпоративных тарифов (6 августа, бета, по умолчанию выключена). Anthropic называет эту проверку «одним слоем защиты».

---

## Что проверить в собственной конфигурации

| Что проверить | Зачем | Где |
|---|---|---|
| Какую модель показывают `/model` и `/status` | Модель Opus по умолчанию менялась в 2026 году как минимум дважды: Opus 5 (v2.1.219), затем Opus 5.5 (v2.1.280) | [Раздел о ценах](../ultimate-guide.md#pricing-model-rates-checked-november-23-2026) |
| Зафиксированные ID моделей в скриптах, CI и frontmatter агентов | В 2026 году на платформах под управлением Anthropic было снято восемь моделей, а в январе снимается Opus 4.5 | [Устаревание моделей](https://platform.claude.com/docs/en/about-claude/model-deprecations) |
| Режим разрешений в общих настройках | Интерактивные сессии без настроенного режима запускаются в автоматическом режиме (v2.1.284), а режим `default` теперь называется Manual | [История релизов](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/7b858fce/guide/core/claude-code-releases.md) |
| `blockWritesOutsideWorkingDirectories` и `denyInsteadOfPrompting` для автоматизированных прогонов | Первый держит файловые инструменты внутри проекта; второй превращает запрос, на который никто не ответит, в отказ. Ни то ни другое не ограничивает shell-команды | [Вехи](#milestones) |
| Есть ли в проекте `CLAUDE.md` или только `AGENTS.md` | Если `CLAUDE.md` отсутствует, Claude Code откатывается на `AGENTS.md`, так что `AGENTS.md` в клонированном репозитории может превратиться в инструкции | [журнал изменений](https://claude.com/changelog/claude-code-reads-agents-md) |
| Доступ песочницы к SSH и облачным логинам после 2.1.341 | Команды в песочнице больше не читают их по умолчанию, что может сломать полагавшиеся на это скрипты | [журнал изменений Claude Code](https://code.claude.com/docs/en/changelog) |
| Версия Claude Code на каждой машине | В 2026 году было опубликовано 23 бюллетеня безопасности, а публикация может отставать от исправления на месяцы. Среди поздних исправлений — исправление файлов запуска shell в v2.1.309 и исправления MCP OAuth и обхода песочницы в v2.1.321 | [Укрепление безопасности](../security/security-hardening.md) |

---

<a id="claims-that-did-not-survive-verification"></a>

## Утверждения, не пережившие проверку

В исходном отчете были эти утверждения. На странице выше они либо опущены, либо исправлены.

**Противоречат первоисточнику:**

| Утверждение отчета | Что говорит первоисточник |
|---|---|
| У моделей Fable нет zero data retention | Подходящие заказчики могут сохранить zero data retention для Fable 5.2 и Mythos 5.2; для остальных действует 30-дневное хранение |
| "Yes Mode" опубликован 6 ноября | Материал датирован 1 ноября |

**Не подтвердилось на просмотренной странице:**

| Утверждение отчета | Что нашлось |
|---|---|
| Подменённое расширение достигло до 5 000 загрузок | На странице Microsoft этого нет — указан только временной интервал. Wired, тоже процитированный в отчете, запретил автоматические чтения |
| Fable 5.1 выпущена 1 или 15 сентября | Страница Anthropic говорит "September 2026" без дня. Claude Code сделала её моделью по умолчанию 1 сентября |
| Эссе Amodei датировано 30 ноября | На странице указано "November 2026" без дня |

Не рассматривается: цены конкурентов, корпоративные кейсы из сообщений агрегаторов, цифры IPO и оценки Anthropic, количество инцидентов на status-странице (страница истории подгружает их через JavaScript, так что прочитать их не удалось) и юридические события (назначение Pentagon и решения суда, урегулирование с авторами, иски музыкальных издателей, европейский Digital Omnibus): судебные репортажи и правительственные страницы отказывали автоматическому считыванию или не содержали нужного утверждения. Рост числа звёзд за 2026 год тоже опущен, поскольку он опирается на снимки архива, сделанные между 18 декабря 2025 и 7 января 2026.
