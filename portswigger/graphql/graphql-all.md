---
tags: [portswigger, graphql, api]
status: reference
note: reference-разбор (не verified-live) — сверить на лабе
updated: 2026-10-27
---

# GraphQL API vulnerabilities — PortSwigger (все лабы)

> [!info] Связка: [[🧠 Methodology#🔎 GraphQL API|чеклист GraphQL]]. Тулза: Burp **InQL** / GraphiQL.

- **Accessing private GraphQL posts** — запросить `blogPost(id:X){postPassword}` с неопубликованным id → утечка приватного поля.
- **Accidental field exposure** — через introspection найти лишнее поле (`user{ ... password}`) не показанное в UI.
- **Finding a hidden endpoint** — перебрать `/graphql`, `/api`, `/graphql/v1`, `/graphql.php`; обойти «introspection disabled» через `__schema` без `()` / суффиксы / POST vs GET.
- **Introspection + schema dump** — полный `IntrospectionQuery` → карта типов/мутаций.
- **Bypassing brute-force via aliases** — одним запросом много попыток login через алиасы:
  ```graphql
  mutation{ a:login(input:{u:"carlos",p:"123"}){token} b:login(input:{u:"carlos",p:"456"}){token} ... }
  ```
  → обход rate-limit (batching).
- **CSRF over GraphQL** — мутация принимает `application/x-www-form-urlencoded` → CSRF-форма меняет email.
- **BOLA через node(id:)** — запросить чужой объект по id/алиасам, обход authz на уровне поля.

> [!warning] VDP: без DoS-через-вложенность; batching для brute — осторожно с rate-rules программы.
