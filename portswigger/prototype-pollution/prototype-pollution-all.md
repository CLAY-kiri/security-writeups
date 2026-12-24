---
tags: [portswigger, prototype-pollution]
status: reference
note: reference-разбор (не verified-live) — сверить на лабе
updated: 2026-10-27
---

# Prototype pollution — PortSwigger (все лабы)

> [!info] Связка: [[🧠 Methodology#🧬 Prototype pollution|чеклист Prototype pollution]].

## Client-side
- **DOM XSS via client-side PP** — source (URL `?__proto__[gadget]=payload`) → merge в объект → gadget-свойство попадает в sink (`script-src`/`transport_url`) → XSS. Детект: `?__proto__[foo]=bar` → в консоли `Object.prototype.foo`.
- **Via flawed deep-merge / JSON.parse** — `{"__proto__":{"gadget":"..."}}` в теле/конфиге.
- **Via browser API / DOM-invader** — Burp **DOM Invader** находит source→gadget→sink автоматически.

## Server-side (Node)
- **Privilege escalation via server-side PP** — JSON с `"__proto__":{"isAdmin":true}` в обновлении профиля → загрязняет Object.prototype → все объекты получают `isAdmin`.
- **Detect without errors** — внедрить свойство, влияющее на ответ/заголовок (напр. `__proto__.status`=вызовет изменение), или `json spaces`/`exposedHeaders`.
- **RCE via server-side PP** — загрязнить `NODE_OPTIONS`/child_process опции (`shell`,`env`) или `execArgv` → RCE (expert).

> [!tip] Детект-маркер: внедрил `__proto__.x` → `x` появился в НЕсвязанном объекте. VDP: RCE/DoS-гаджеты доказывать безопасно, без DoS.
