# Формат сводок сессий / Session summary format

**RU:** Для каждой завершённой сессии создавайте `local/ai/session_summaries/<YYYYMMDDTHHMMSSZ>.md` со структурой ниже. Формат имени не содержит двоеточий и работает в Windows, Linux и macOS.

**EN:** Create `local/ai/session_summaries/<YYYYMMDDTHHMMSSZ>.md` for each completed session using the structure below. The filename format has no colons and works on Windows, Linux, and macOS.

```
# Контекст / Context
# Системные указания / System directives
# Ключевые файлы / Key files (path:line — короткий комментарий / short note)
# Последние события / Recent events (нумерованный список / ordered list)
# Проблемы и решения / Issues & fixes
# Рекомендации / Next steps (checkbox list)
# Дополнительные материалы / Additional materials (логи, артефакты / logs, artifacts)
# Открытые вопросы / Pending items
```

**RU:** Сводки ускоряют hand-off: следующий ассистент видит последние действия и нерешённые вопросы. Скрипт `local/ai/scripts/collect_open_items.py` автоматически собирает из них незакрытые пункты.

**EN:** Summaries speed up hand-offs: the next assistant instantly sees recent steps and pending items. `local/ai/scripts/collect_open_items.py` aggregates “Recommendations / Pending items” from these files automatically.
