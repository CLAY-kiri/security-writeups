---
tags: [portswigger, information-disclosure]
status: reference
note: reference-разбор (не verified-live) — сверить на лабе
updated: 2026-10-27
---

# Information disclosure — PortSwigger (все лабы)

> [!info] Связка: [[🧠 Methodology#🕵️ Information disclosure|чеклист Information disclosure]].

- **Error messages** — изменить тип параметра (`productId=foo`) → stack-trace с версией фреймворка → эксплойт под версию.
- **On debug page** — найти `/cgi-bin/phpinfo.php` (из /robots, комментов, предыдущих ответов) → секрет-ключ в окружении.
- **Backup files** — `/robots.txt`→`/backup`; `.bak` исходник (`ProductTemplate.java.bak`) → в нём hardcoded DB-пароль → `/admin`.
- **Authentication bypass info** — заголовок отладки (`X-Custom-IP-Authorization`/подобное) раскрывается в verbose-ответе.
- **Version control history** — доступ к `/.git/` → скачать репо (git-dumper) → в истории коммитов admin-пароль.
- **Info in HTTP TRACE/headers** — TRACE отражает внутренние заголовки.

> [!warning] Scope: голый version/banner-disclosure обычно **OOS** — репортить только если ведёт к секрету/доступу (как `.git`→пароль, `.bak`→креды).
