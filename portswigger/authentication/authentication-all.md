---
tags: [portswigger, authentication]
status: reference
note: компендиум; часть под-лаб уже решена (ссылки ниже), остальное — reference
updated: 2026-10-27
---

# Authentication — PortSwigger (все лабы)

> [!info] Связка: [[🧠 Methodology#🔐 Authentication|чеклист Authentication]]. ⚠️ Brute — осторожно с lockout/rate-rules программы.

## Username enumeration / brute (password-based)
- **Via different responses** ✅ [[username-enum-different-responses]] — разный текст ошибки для валидного юзера → собрать список → брут пароля.
- **Via subtly different responses** — крошечная разница (точка/пробел) — грепать по длине/регулярке в Intruder.
- **Via response timing** — валидный юзер + длинный пароль → дольше ответ; обойти IP-блок через `X-Forwarded-For`.
- **Via account lock** ✅ [[username-enum-account-lock]] — после N попыток валидный юзер лочится (разный ответ) → enum, затем брут.
- **Broken brute-force, IP block** ✅ [[broken-bruteforce-ip-block]] — счётчик сбрасывается при успешном логине в свой акк → чередовать свой логин и попытку по жертве.
- **Multiple credentials per request** — массив паролей в одном JSON-запросе → обход rate-limit.

## 2FA
- **Simple bypass** ✅ [[2fa-simple-bypass]] — после логина пропустить 2FA-страницу, зайти напрямую на `/my-account`.
- **Broken logic** — cookie `verify=user` задаёт, чей код проверяется → сменить на `carlos`, брут его 2FA-кода (Turbo Intruder).
- **Bypass via brute-force** — медленный брут 4-значного кода с переустановкой сессии (macro).

## Reset / change / cookie
- **Password reset broken logic** ✅ [[password-reset-broken-logic]] — reset принимает `username` в теле без привязки токена → сбросить чужой.
- **Reset poisoning via middleware** — `X-Forwarded-Host` → ссылка сброса на свой домен → токен в access-log.
- **Password brute-force via password-change** — форма смены пароля с current+new даёт разные ответы → enum/brute через неё.
- **Brute-forcing stay-logged-in cookie** — cookie = base64(`user:md5(pass)`) → офлайн-брут → подделать.
- **Offline password cracking** — XSS → украсть stay-logged-in cookie → расшифровать → пароль.

> [!tip] BB-чеклист: enum (ответы/тайминг/лок), слабая политика, 2FA-пропуск/привязка, reset-poisoning (Host), stateless-cookie.
