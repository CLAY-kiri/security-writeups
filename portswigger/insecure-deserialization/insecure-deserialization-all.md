---
tags: [portswigger, deserialization]
status: reference
note: reference-разбор (не verified-live) — сверить на лабе
updated: 2026-10-27
---

# Insecure deserialization — PortSwigger (все лабы)

> [!info] Связка: [[🧠 Methodology#🧟 Insecure deserialization (+ blind / gadget)|чеклист Deserialization]].

- **Modifying serialized objects (PHP)** — cookie = base64(PHP serialized) `O:4:"User":...{s:5:"admin";b:0}` → поменять `admin` на `b:1` → админ.
- **Modifying data types (PHP loose compare)** — сменить тип `access_token` на `int 0` / `username` сравнение `0==` → обход.
- **Arbitrary object injection (PHP)** — найти magic-метод `__destruct`/`__wakeup` в исходнике (утёк через `.bak`/`.phps`) → сконструировать объект с опасным свойством (file delete).
- **Gadget chains (PHP phpggc)** — `phpggc` сгенерить цепочку под фреймворк (Symfony/Laravel) → RCE/file-read; найти secret для подписи cookie.
- **Java gadget (ysoserial)** — cookie = Java serialized (`rO0`); `java -jar ysoserial CommonsCollections4 'cmd'` → base64 → заменить cookie → RCE.
- **Custom gadget (Java/PHP)** — построить цепочку из классов приложения (из исходника) — read-file/pre-auth.
- **Ruby gadget** — универсальная цепочка для `Marshal.load`.
- **Documented/known gadget via Apache Commons** — подобрать нужную версию payload.

> [!warning] VDP: доказывать безопасно (benign-команда через OOB / чтение неинвазивного), без деструктива.
