---
tags: [portswigger, web-cache-deception]
status: reference
note: reference-разбор (не verified-live) — сверить на лабе
updated: 2026-10-27
---

# Web cache deception — PortSwigger (все лабы)

> [!info] Связка: [[🧠 Methodology#🎭 Web cache deception|чеклист Cache deception]].

- **Exploiting path delimiters** — кэш и origin по-разному парсят `;`/`%2F`: `/my-account;foo.js` → origin отдаёт приватный `/my-account`, кэш видит `.js` → кэширует приватный ответ под публичным URL.
- **Path mapping discrepancies** — `/my-account/foo.js` (origin игнорит суффикс-сегмент, кэш кэширует по расширению).
- **Delimiter decoding** — `%23`/`%3F`/`%2e` различно декодятся кэшем vs origin.
- **Static directory** — `/static/..%2fmy-account` traversal в «кэшируемую» директорию.
- **Exploit flow:** сгенерить ссылку с приватным ресурсом + статик-суффикс → жертва (админ) открывает → приватный ответ (её данные/API-key) кэшируется → ты читаешь по тому же URL без auth.

> [!tip] Тест на **своём** аккаунте: открыть `/account;x.js`, затем без cookie — вернулись твои приватные данные из кэша = подтверждено. Closure: чтение приватных данных из кэша.
