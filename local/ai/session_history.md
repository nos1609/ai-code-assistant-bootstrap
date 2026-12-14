# Журнал сессии — <YYYY-MM-DD> / Session history — <YYYY-MM-DD>

Этот файл хранит локальную хронологию действий ассистентов (`gemini`, `qwen`, `codex`, `copilot`, `claude`) и служит общим блокнотом для выводов, договорённостей, журналов и ссылок на артефакты.

## Полезные ссылки / Helpful resources
- `<docs/runbooks/manuals>`

## Хронология / Timeline
1. `<ISO-время>` — `<действие: чтение AGENTS.md, запуск bootstrap_check, консультация gemini ...>`
2. `<ISO-время>` — `<список команд или наблюдений>`

## Решения и договорённости / Agreements
- `<коротко сформулируйте вывод + ссылка на файл/строку>`

## Открытые вопросы / Pending topics
- `<TODO / вопрос пользователя / ожидаемая проверка>`

## Проверки / Checks
- `./local/ai/scripts/bootstrap_check.sh` — `<OK/FAIL + суть вывода>`
- `<другая команда>` — `<результат, путь к логам>`

## Логи и hand-off / Logs & hand-off
- **RU:** Для каждой консультации укажите время в формате ISO 8601 UTC и ссылку на каталог запуска в `tmp/ai/`. Внесите эти данные в `local/ai/<assistant>/sessions.log` и `requests.log`.
  **EN:** Record each consultation in `local/ai/<assistant>/sessions.log` and `requests.log`. Include the ISO 8601 UTC timestamp and a link to the run directory under `tmp/ai/`.
- **RU:** Для hand-off перечисляем открытые задачи, текущие `sandbox_mode`/`network_access`/`approval_policy`, и ссылки на свежие сводки `local/ai/session_summaries/<YYYYMMDDTHHMMSSZ>.md`.
  **EN:** For hand-offs list open tasks, current `sandbox_mode`/`network_access`/`approval_policy`, and provide links to `local/ai/session_summaries/<YYYYMMDDTHHMMSSZ>.md`.

## Сводки / Summaries
- `<YYYYMMDDTHHMMSSZ.md>` — `<короткое описание содержания>`
