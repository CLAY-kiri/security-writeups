---
tags: [portswigger, web-cache-poisoning]
status: reference
note: reference-разбор (не verified-live) — ⚠️ shared cache; сверить на лабе
updated: 2026-10-27
---

# Web cache poisoning — PortSwigger (все лабы)

> [!info] Связка: [[🧠 Methodology#🧪 Web cache poisoning (⚠️ shared)|чеклист Cache poisoning]]. ⚠️ На BB: не травить реальный общий кэш.

- **Unkeyed header** — `X-Forwarded-Host: exploit` отражается в `<script src>` → отравить кэш → жертвам грузится твой JS. (Определить unkeyed через `X-Cache: hit/miss`, `Age`.)
- **Unkeyed cookie** — значение cookie отражается и кэшируется.
- **Multiple headers** — цепочка `X-Forwarded-Host` + `X-Forwarded-Scheme: nothttp` (форс редиректа/абсолютного URL).
- **Unkeyed query / cache key normalization** — `?param` исключён из ключа, но влияет на ответ → отравить.
- **Fat GET / parameter cloaking** — дублирующий параметр, который кэш не видит, а бэк видит.
- **Cache key injection / internal cache** — `Host`-инъекция, нормализация.
- **DOM-based via poisoned config** — отравить unkeyed-вход, влияющий на JSON-конфиг, который читает клиентский sink → XSS всем.

> [!warning] Детект через `Age`/`X-Cache`/`Vary`; на реальной цели — **только уникальный собственный ключ/параметр**, НЕ травить общий путь (задевает других = против VDP).
