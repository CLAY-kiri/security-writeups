---
tags: [portswigger, race-conditions]
status: reference
note: reference-разбор (не verified-live) — ⚠️ careful; сверить на лабе
updated: 2026-10-27
---

# Race conditions — PortSwigger (все лабы)

> [!info] Связка: [[🧠 Methodology#🏁 Race conditions (TOCTOU)|чеклист Race conditions]]. Тулза: Burp **Repeater group → single-packet attack** / Turbo Intruder.

- **Limit overrun** — применить промокод/гифткарту N раз параллельно (single-packet, HTTP/2) до того как состояние обновится → скидка×N.
- **Bypass rate limit (hidden single-packet)** — отправить все попытки входа одним пакетом → обойти счётчик.
- **Multi-endpoint race** — добавить товар в корзину и оформить заказ параллельно до списания баланса → купить дороже баланса.
- **Single-endpoint race** — параллельная смена email: получить состояние «подтверждён» для чужого домена.
- **Partial construction** — зарегать юзера; в окне частичной инициализации (до установки пароля/верификации) использовать недособранный аккаунт.
- **Time-sensitive (predictable token)** — два reset-запроса в одну секунду → одинаковый «случайный» токен.

> [!warning] VDP-критично: только **обратимые** минимальные действия, без финансового/дата-ущерба и спама (no-DoS/rate-rules). Closure: доказанный overrun (например 2 применения там, где лимит 1).
