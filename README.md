# Claude Code Ultimate Guide — перевод на русский

Неофициальный перевод на русский ядра **[Claude Code Ultimate Guide](https://github.com/FlorianBruniaux/claude-code-ultimate-guide)** — большого руководства по Claude Code: агенты, контекст, хуки, MCP, безопасность, рабочие процессы.

- **Автор оригинала:** Florian Bruniaux — [сайт гайда](https://cc.bruniaux.com/), [репозиторий](https://github.com/FlorianBruniaux/claude-code-ultimate-guide).
- **Переведено с версии:** v3.47.0, коммит [`7b858fce`](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/tree/7b858fce) от 11.12.2026.
- **Лицензия:** [CC BY-SA 4.0](LICENSE), как у оригинала ([на русском](https://creativecommons.org/licenses/by-sa/4.0/deed.ru)).
- Перевод не связан с автором оригинала и не одобрен им. Оригинал обновляется почти ежедневно — свежие сведения ищите там; при расхождении прав оригинал.

## Что переведено

| Раздел | Файл оригинала |
|---|---|
| [Полное руководство по Claude Code](guide/ultimate-guide.md) | `ultimate-guide.md` |
| [Инженерия обвязки агента (harness engineering)](guide/core/agent-harness.md) | `core/agent-harness.md` |
| [Границы понятий об ИИ](guide/core/ai-concept-boundaries.md) | `core/ai-concept-boundaries.md` |
| [Паттерны проектирования ИИ для Claude Code: справочник по реализации](guide/core/ai-design-patterns.md) | `core/ai-design-patterns.md` |
| [Как устроен Claude Code: архитектура и внутреннее устройство](guide/core/architecture.md) | `core/architecture.md` |
| [Claude в 2026 году: хронология изменений и источники](guide/core/claude-2026-year-in-review.md) | `core/claude-2026-year-in-review.md` |
| [Паттерны сообщества и справочные материалы](guide/core/community-patterns.md) | `core/community-patterns.md` |
| [Computer use в Claude Code](guide/core/computer-use.md) | `core/computer-use.md` |
| [Инженерия контекста](guide/core/context-engineering.md) | `core/context-engineering.md` |
| [Глоссарий](guide/core/glossary.md) | `core/glossary.md` |
| [Справочник по событиям хуков](guide/core/hooks-events-reference.md) | `core/hooks-events-reference.md` |
| [Известные проблемы и критические ошибки](guide/core/known-issues.md) | `core/known-issues.md` |
| [Инженерия циклов и графов](guide/core/loop-graph-engineering.md) | `core/loop-graph-engineering.md` |
| [Системы памяти](guide/core/memory-systems.md) | `core/memory-systems.md` |
| [Справочник по методологиям разработки](guide/core/methodologies.md) | `core/methodologies.md` |
| [Справочник по настройкам Claude Code](guide/core/settings-reference.md) | `core/settings-reference.md` |
| [Паттерны проектирования скиллов](guide/core/skill-design-patterns.md) | `core/skill-design-patterns.md` |
| [Справочник встроенных инструментов](guide/core/tools-reference.md) | `core/tools-reference.md` |
| [Claude Code: визуальное справочное руководство](guide/core/visual-reference.md) | `core/visual-reference.md` |
| [Агентное пентестирование: область действия, доказательства, воздействие данных](guide/security/agentic-pentesting.md) | `security/agentic-pentesting.md` |
| [Конфиденциальность данных в Claude Code: о чём умалчивают официальные документы](guide/security/data-privacy.md) | `security/data-privacy.md` |
| [Корпоративное управление ИИ для Claude Code](guide/security/enterprise-governance.md) | `security/enterprise-governance.md` |
| [Правила безопасности в production](guide/security/production-safety.md) | `security/production-safety.md` |
| [Изоляция песочницы для кодинг-агентов](guide/security/sandbox-isolation.md) | `security/sandbox-isolation.md` |
| [Встроенная песочница в Claude Code](guide/security/sandbox-native.md) | `security/sandbox-native.md` |
| [Руководство по усилению безопасности](guide/security/security-hardening.md) | `security/security-hardening.md` |

Не переводились: журнал релизов (`core/claude-code-releases.md`), `credits`, `translations`, а также остальные разделы репозитория (обзоры экосистемы, рабочие процессы, примеры, квизы, whitepapers, шаблоны). Ссылки на них из перевода ведут в оригинал на GitHub на тот же коммит.

## Изменения относительно оригинала

Требование CC BY-SA — указать, что изменено:

1. Текст переведён на русский: машинный перевод моделью Qwen кусками по ~7 КБ с единым словарём терминов, автоматической сверкой каждого куска (код, картинки, заголовки, таблицы, ссылки, инлайн-код не должны меняться) и выборочной вычиткой человеком. Возможны неточности — подробнее в [TRANSLATION.md](TRANSLATION.md).
2. Блоки кода, команды, инлайн-код, URL, YAML-шапки файлов и названия продуктов оставлены как в оригинале.
3. Перед переведёнными заголовками добавлены HTML-якоря с английскими именами (`<a id="1-quick-start-day-1">`), чтобы оглавления и ссылки вида `#раздел` работали.
4. Ссылки на непереведённые файлы заменены абсолютными ссылками на оригинал; в начало каждого файла добавлена строка об авторстве и лицензии.
5. Картинки скопированы из оригинала без изменений (только те, на которые ссылается перевод).

## Как использовать

Начните с [guide/ultimate-guide.md](guide/ultimate-guide.md). Файлы — обычный Markdown: читаются на GitHub, в Obsidian, любом редакторе.

Ошибки перевода — в [Issues](../../issues) этого репозитория; ошибки по существу — автору оригинала.
