---
tags: [portswigger, oauth]
status: reference
note: reference-разбор (не verified-live) — сверить на лабе
updated: 2026-10-27
---

# OAuth authentication — PortSwigger (все лабы)

> [!info] Связка: [[🧠 Methodology#🪪 OAuth / OIDC|чеклист OAuth]].

- **Authentication bypass via OAuth implicit flow** — клиент доверяет email из POST `/authenticate` после implicit-флоу → подменить `email` на `carlos@...` (сервер не сверяет с токеном).
- **Forced OAuth profile linking (CSRF)** — отсутствует `state` на привязке соц-аккаунта → CSRF: привязать свой соц-аккаунт к сессии жертвы (или наоборот) → войти в её аккаунт.
- **OAuth account hijack via redirect_uri** — `redirect_uri` слабо валидируется → подставить свой (`&redirect_uri=https://exploit/...`) → перехватить `code` жертвы → обменять на её сессию.
- **Stealing codes/tokens via open redirect** — `redirect_uri` на разрешённом хосте + open-redirect на нём → увести `code`/token на свой сервер (через Referer/redirect-chain).
- **SSRF via OpenID dynamic client registration** — зарегать клиента с `logo_uri`/`jwks_uri` на internal → сервер фетчит → SSRF к metadata.
- **Flawed csrf / scope upgrade** — переиспользование code, `prompt=none`, расширение scope в повторном запросе.

> [!tip] Чеклист: `redirect_uri` (точная валидация?), `state` (есть/проверяется?), code-reuse, утечка через Referer, dynamic-registration SSRF.
