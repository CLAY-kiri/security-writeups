# 🧪 Security Writeups

Разборы CTF-задач и лабораторий по безопасности веб-приложений. Цель — показать методологию: от разведки до эксплуатации и privesc, с объяснением техник.

> ⚠️ Публикуются только **учебные** и **собственные лабораторные** материалы. Разборы реальных bug-bounty программ сюда не входят (правила программ / NDA). Флаги и учётные данные в разборах намеренно скрыты (`REDACTED`).

## 📁 Содержание

### 🏙️ [AUESCity — собственный киберполигон](./auescity)
Изолированная лаборатория из 7 уязвимых сервисов (дипломный проект), каждый с цепочкой `user → root`:

| Сервис | Стек | Техники |
|--------|------|---------|
| CityHall | Apache / PHP | File Upload → Cron PrivEsc |
| Hospital | Python / Flask | SQLi → SSH Key → Python lib hijack |
| Mall | Node.js / Express | JWT Key Confusion + SUID PATH injection |
| Police | Apache / PHP | LFI → `.bash_history` → sudo `vim` GTFOBins |
| University | Python / Flask | SQLi + File Upload + Python lib hijack |
| ISP | vsftpd / Docker | Anonymous FTP → Docker escape |
| Bank | Python / Flask | Pickle deserialization RCE + Cron |

### 🎓 [PortSwigger Web Security Academy](./portswigger)
Разборы по топикам академии: техники, пейлоады и пошаговая эксплуатация — SQLi, XSS, SSRF, SSTI, XXE, JWT, access control, business logic, deserialization, NoSQL, CORS, CSRF, file upload и др.

## 🛠️ Инструменты
Burp Suite · OWASP ZAP · Nmap · ffuf / Gobuster · sqlmap · Wireshark · Python / Bash
