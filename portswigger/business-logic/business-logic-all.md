---
tags: [portswigger, business-logic]
status: reference
note: reference-разбор (не verified-live) — сверить на лабе
updated: 2026-10-27
---

# Business logic — PortSwigger (все лабы)

> [!info] Связка: [[🧠 Methodology#🧰 Business logic|чеклист Business logic]].

- **Excessive trust in client-side controls** — цена в POST-параметре → изменить `price=0`/низкую.
- **2FA broken logic** — после шага-1 выставляется cookie `verify=user`; сменить на `verify=carlos`, затем запросить/перебрать его 2FA.
- **High-level logic flaw** — отрицательное `quantity` (`-1`) → отрицательная сумма/обнуление корзины; скидки.
- **Low-level logic flaw** — целочисленное переполнение `quantity` (слать 99 много раз до overflow) → цена «оборачивается» в отрицательную.
- **Inconsistent security controls** — регистрация с `@dontwannacry.com` даёт доступ к admin; зарегаться обычным email, сменить email на corp через профиль → получить привилегии.
- **Flawed enforcement of logic** — `/cart` принимает произвольный `productId`/`quantity`, в т.ч. с чужими значениями; купить дороже «в кредит».
- **Weak isolation on dual-use endpoint** — endpoint смены пароля принимает `username` без current-password при наличии параметра → сменить пароль администратора.
- **Insufficient workflow validation** — пропустить шаг оплаты: сразу дёрнуть `/cart/order-confirmation?order-confirmed=true`.
- **Auth bypass via encryption oracle** — использовать шифрующий «stay-logged-in»/comment как oracle для подделки cookie.
- **Infinite money (chained)** — gift-card + скидочный код + reorder-петля → бесконечный баланс.

> [!warning] VDP: доказывать минимально и **обратимо**, без реального финансового ущерба.
