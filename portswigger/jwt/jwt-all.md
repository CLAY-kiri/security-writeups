---
tags: [portswigger, jwt]
status: reference
note: reference-разбор (не verified-live) — сверить на лабе
updated: 2026-10-27
---

# JWT attacks — PortSwigger (все лабы)

> [!info] Связка: [[🧠 Methodology#🎫 JWT attacks|чеклист JWT]]. Тулза: Burp **JWT Editor** extension.

- **No signature verification** — сервер не проверяет подпись: сменить `sub` на `administrator`, оставить/пустую подпись → `/admin`.
- **Flawed signature (accept none)** — `alg:none` (или `None`/`nONE`): заголовок `{"alg":"none"}`, payload `sub:administrator`, пустая подпись (с точкой на конце).
- **Weak signing key (brute HMAC)** — `hashcat -m 16500 jwt wordlist` (secrets.txt) → нашёл secret → пере-подписать с `sub:administrator` тем же secret.
- **JWK header injection** — в JWT Editor сгенерить RSA-ключ, встроить свой `jwk` в заголовок, подписать своим ключом → сервер доверяет встроенному jwk.
- **JKU header injection** — `jku` указывает на свой exploit-сервер с JWK Set; подписать своим ключом → сервер тянет ключ по jku.
- **KID path traversal** — `kid` используется как путь к ключу: `kid:"../../../../../../dev/null"` + подписать пустым ключом (HMAC с null-byte/пустой) → подпись «валидна».
- **Algorithm confusion (RS256→HS256)** — взять публичный RSA-ключ сервера (`/jwks.json` или вывести из 2 токенов), использовать его как HMAC-secret, подписать HS256 → сервер валидирует RS-публичным ключом как HMAC.

> [!tip] Всегда: декодировать токен, тронуть `role`/`sub`/`isAdmin`/`exp`, проверить реакцию на `alg:none` и неверную подпись.
