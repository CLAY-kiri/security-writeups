---
tags: [portswigger, access-control]
status: reference
note: reference-разбор (не verified-live) — сверить при запуске лаб
updated: 2026-10-27
---

# Access control — PortSwigger (все лабы)

> [!info] Связка: [[🧠 Methodology#🚪 Access Control / Authz|чеклист Access Control]]. Reference — техника+шаги; верифицировать на живой лабе.

## Vertical privesc
**Unprotected admin functionality** — `/robots.txt`/`/sitemap.xml` или гадать `/administrator-panel`; доступ напрямую без роли.
**Unprotected admin — unpredictable URL** — URL админки утекает в JS-бандле (грепнуть `admin` в исходнике страницы).
**User role controlled by request parameter** — в ответе/запросе `Admin=false` cookie или поле → выставить `true`. Либо роль в JSON профиля → mass-assignment.
**User role can be modified in user profile** — сменить email-роут принимает `roleid` в теле → отправить `roleid:2` при обновлении профиля → стать админом.
**URL-based access control circumvent** — фронт режет `/admin`, но бэк уважает `X-Original-URL: /admin` (или `X-Rewrite-URL`). POST `/?username=...&action=upgrade` через override.
**Method-based** — права проверяются на POST, но не на `GET`/иной метод → сделать привилегированное действие другим методом.

## Horizontal privesc (IDOR)
**User ID controlled by request param** — `/my-account?id=carlos` → сменить id → чужой аккаунт/API-ключ.
**+ unpredictable GUID** — id=GUID, но GUID другого юзера утекает (в посте блога/отзыве) → подставить.
**Horizontal→vertical** — сменить id на `administrator`, вытащить его API-ключ/пароль из ответа → войти админом.
**IDOR (insecure direct object ref)** — `/download-transcript/2.txt` → перебрать номер → чужой транскрипт (статик-файл по предсказуемому имени).

## Multi-step / referer
**Multi-step process no access control** — админ-действие в 2 шага; шаг-2 (confirm POST) не проверяет роль → слать шаг-2 напрямую.
**Referer-based access control** — `/admin` защищён, но подфункции `/admin/delete` пускают по заголовку `Referer: .../admin` → подделать Referer.

> [!tip] Паттерн теста на BB: любой `id`/`role`/`action` в запросе → подмена; фронт-скрытие ≠ контроль (override-заголовки); write-действия проверять отдельно от read.
