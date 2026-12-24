---
tags: [portswigger, host-header]
status: reference
note: reference-разбор (не verified-live) — сверить на лабе
updated: 2026-10-27
---

# HTTP Host header attacks — PortSwigger (все лабы)

> [!info] Связка: [[🧠 Methodology#🪪 HTTP Host header attacks|чеклист Host header]].

- **Basic password reset poisoning** — сменить `Host:` на свой exploit-домен → письмо сброса приходит жертве со ссылкой на твой домен → забрать токен из access-log → сбросить её пароль.
- **Host header auth bypass** — `/admin` отдаёт 403 извне, но доверяет `Host: localhost` → поставить `Host: localhost` → доступ к админке.
- **Routing-based SSRF** — `Host:` используется для роутинга → подставить internal `192.168.0.1`/`169.254.169.254` → SSRF к internal/metadata.
- **SSRF via flawed request parsing** — absolute-URI в request-line (`GET https://target/ ...`) + свой `Host` → обойти фронт-валидацию.
- **Host validation bypass** — обходы: `X-Forwarded-Host: evil`, дубль `Host`, `Host: target.evil`, порт-инъекция (`target:evil`), line-wrapping (` Host:` с отступом).
- **Web cache poisoning via Host** → см. [[web-cache-poisoning-all]].
- **Password reset poisoning via dangling markup** — вставить `Host`/middleware-заголовок так, чтобы утащить токен через dangling-markup в письме.

> [!tip] Всегда тестить: `X-Forwarded-Host`, дубль/абсолютный Host на reset-флоу и роутинге.
