---
tags: [portswigger, dom, dom-xss]
status: reference
note: reference-разбор (не verified-live) — требует браузер; сверить на лабе
updated: 2026-10-27
---

# DOM-based vulnerabilities — PortSwigger (все лабы)

> [!info] Связка: [[🧠 Methodology#🌐 DOM-based (redirect / postMessage / cookie)|чеклист DOM-based]].

## DOM XSS (source → sink)
- **document.write (source location.search)** — `?search=...` попадает в `document.write` внутри `<img src>`: `"><svg onload=alert(1)>`.
- **innerHTML** — `element.innerHTML = location.search` → `<img src=x onerror=alert(1)>`.
- **location.hash → jQuery `$(...)` selector / `.html()`** — `#<img src=x onerror=alert(1)>`.
- **jQuery `$.attr()` href (`location.search`)** — `javascript:alert(1)` в параметр.
- **AngularJS source (ng-app)** — `{{constructor.constructor('alert(1)')()}}`.
- **Reflected/stored DOM XSS** — через `eval`/JSON.

## Прочие DOM-sink
- **DOM open-redirect** — `location = location.hash.slice(1)` → `#https://evil` (⚠️ сам по себе OOS — цепочка).
- **Cookie manipulation** — source → `document.cookie` → ценно в цепочке.
- **Web messaging (postMessage)** — обработчик без проверки `event.origin` пишет в `innerHTML`/`location`: отправить `iframe.postMessage('<img src=x onerror=...>','*')` с exploit-страницы.
- **Client-side prototype pollution** → см. [[prototype-pollution-all]].

> [!tip] Метод: грепать бандл по синкам (`innerHTML`,`document.write`,`eval`,`location`,`postMessage`,`setTimeout`) и трассировать от source (`location.*`,`document.referrer`,`postMessage`).
