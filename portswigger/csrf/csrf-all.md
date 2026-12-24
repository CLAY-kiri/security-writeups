---
tags: [portswigger, csrf]
status: reference
note: reference-разбор (не verified-live) — требует exploit-сервер; сверить на лабе
updated: 2026-10-27
---

# CSRF — PortSwigger (все лабы)

> [!info] Связка: [[🧠 Methodology#🎣 CSRF (⚠️ scope)|чеклист CSRF]]. ⚠️ На BB: только чувствительное действие; unauth/no-sensitive = OOS.

- **No defenses** — auto-submit форма на exploit-сервере POST `/my-account/change-email`.
- **Token not tied to session** — взять валидный токен из своей сессии, вшить в CSRF-форму для жертвы (токен из общего пула).
- **Token tied to non-session cookie** — зафиксировать свой `csrfKey` жертве через `Set-Cookie` трюк (search-header injection) + соответствующий токен.
- **Token duplicated in cookie** — «double submit»: задать cookie `csrf=fake` и поле `csrf=fake` (совпадают → проходит).
- **Token in request but not validated / only on POST** — убрать параметр токена / сменить метод на GET.
- **SameSite Lax bypass (method override)** — GET-версия действия, или `_method=POST` override; редирект-гаджет для top-level навигации.
- **SameSite Strict bypass via client-side redirect / sibling domain** — использовать on-site open-redirect или поддомен с XSS.
- **Referer validation broken** — Referer проверяется, но: убрать Referer (`<meta name=referrer content=no-referrer>`), либо целевой URL в query своего Referer (`Referer-ends-with`/`contains` обход).

> [!warning] VDP-PoC: auto-submit HTML на своём exploit-хосте, действие — безвредная смена (email на свой тест-алиас). Не трогать чужие аккаунты.
