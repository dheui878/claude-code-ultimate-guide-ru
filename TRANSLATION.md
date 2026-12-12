# Как сделан перевод

Перевод машинный, с проверкой. Порядок:

1. Каждый файл разрезан на куски по ~7 КБ по границам абзацев (большие таблицы — по строкам). Блоки кода, картинки, YAML-шапки и служебные HTML-строки заменены заглушками: модель их не видит и не может испортить; при сборке они возвращены байт в байт.
2. Каждый кусок переведён моделью Qwen (без режима рассуждений) по одному и тому же заданию: полный перевод без сокращений и пересказа, термины — по словарю ниже, код, ссылки, имена продуктов и элементов интерфейса не переводить.
3. Каждый перевод сверён скриптом с оригиналом: те же заглушки, заголовки тех же уровней, таблицы с тем же числом строк и ячеек, тот же инлайн-код, URL и адреса ссылок, разумная длина, нет непереведённых абзацев. Не прошёл — повторная попытка; механические ошибки (изменённый моделью инлайн-код или адрес) исправлены из оригинала.
4. Выборочная вычитка: случайные куски «оригинал ↔ перевод» абзац к абзацу, соблюдение словаря по всем кускам.
5. Проверка сборки: блоки кода и картинки в каждом файле совпадают с оригиналом; битых внутренних ссылок не больше, чем в оригинале.

Чего проверка не гарантирует: точность каждой фразы. Вычитан не весь текст — если смысл кажется странным, сверьтесь с оригиналом (ссылка в начале каждого файла).

## Словарь терминов

| English | Русский | Примечание |
|---|---|---|
| agent | агент |  |
| subagent / sub-agent | под-агент |  |
| agentic | агентный |  |
| agent loop | цикл агента |  |
| harness | обвязка (harness) | при первом упоминании в куске — с английским в скобках |
| harness engineering | инженерия обвязки (harness engineering) |  |
| skill | скилл | навык Claude Code (SKILL.md); не «умение» |
| hook | хук | событийный хук Claude Code |
| slash command | слэш-команда |  |
| prompt | промпт |  |
| system prompt | системный промпт |  |
| prompt engineering | промпт-инжиниринг |  |
| prompt injection | prompt injection (внедрение инструкций) |  |
| context window | контекстное окно |  |
| context engineering | инженерия контекста |  |
| context rot | деградация контекста (context rot) |  |
| compaction / compact | сжатие контекста (compaction) | команда /compact — как есть |
| token | токен |  |
| tool / tool call | инструмент / вызов инструмента |  |
| MCP server | MCP-сервер |  |
| memory | память |  |
| session | сессия |  |
| resume | возобновить (сессию) |  |
| checkpoint / rewind | контрольная точка / откат |  |
| handoff | передача (handoff) |  |
| workflow | рабочий процесс |  |
| pattern / anti-pattern | паттерн / антипаттерн |  |
| best practices | лучшие практики |  |
| guardrails | ограничители |  |
| permission / permission mode | разрешение / режим разрешений |  |
| allow / deny rules | правила разрешения / запрета |  |
| sandbox | песочница |  |
| worktree | worktree | git worktree — не переводить |
| repository / repo | репозиторий |  |
| codebase | кодовая база |  |
| commit | коммит |  |
| pull request / PR | pull request (PR) |  |
| code review | код-ревью |  |
| pipeline | конвейер | CI/CD-pipeline — тоже «конвейер» |
| headless mode | режим headless (без интерфейса) |  |
| plugin / marketplace | плагин / маркетплейс |  |
| output style | стиль вывода |  |
| status line / statusline | строка статуса |  |
| settings | настройки |  |
| orchestration / orchestrator | оркестрация / оркестратор |  |
| fan-out | параллельный запуск (fan-out) |  |
| human-in-the-loop | с участием человека (human-in-the-loop) |  |
| reasoning / thinking | рассуждения |  |
| extended thinking | расширенные рассуждения (extended thinking) |  |
| effort level | уровень усилий (effort) |  |
| hallucination | галлюцинация |  |
| eval / evals | оценка (eval) / оценки (evals) |  |
| benchmark | бенчмарк |  |
| ground truth | эталон |  |
| scaffolding | каркас |  |
| spec-driven development | разработка от спецификации (spec-driven development) |  |
| vibe coding | вайб-кодинг |  |
| one-shot / few-shot | с первой попытки / с примерами (few-shot) |  |
| rate limit | лимит запросов |  |
| enterprise | корпоративный | тариф Enterprise — как есть |
| governance | управление (governance) |  |
| audit log | журнал аудита |  |
| least privilege | минимальные привилегии |  |
| blast radius | радиус поражения |  |
| secret | секрет | API-ключи, пароли |
| supply chain | цепочка поставок |  |
| threat model | модель угроз |  |
| Quick Start | Быстрый старт |  |
| cheatsheet | шпаргалка |  |
| TL;DR | Коротко |  |
| Pro tip / Tip | Совет |  |
| Note | Примечание |  |
| Warning | Внимание |  |
| Use case | Сценарий применения |  |
| Trade-offs | Компромиссы |  |
