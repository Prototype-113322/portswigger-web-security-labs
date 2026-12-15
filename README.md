# PortSwigger Web Security Academy — Lab Write-ups

Personal write-ups and traffic analysis from the **Server-Side Vulnerabilities** learning path on [PortSwigger's Web Security Academy](https://portswigger.net/web-security), completed using **Burp Suite** (Proxy, Repeater).

Each lab folder contains my own analysis of the vulnerable request flow, the payload used to solve it, and screenshots captured during the exercise.

![Labs Completed](https://img.shields.io/badge/Labs%20Completed-15-success?style=for-the-badge)
![Tool](https://img.shields.io/badge/Tool-Burp%20Suite-FF6633?style=for-the-badge&logo=burpsuite&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-PortSwigger%20Academy-0078D4?style=for-the-badge)

---

## 📂 Index

| # | Lab | Category | Difficulty |
|---|---|---|---|
| 01 | [File Path Traversal](<Server-Side Vulnerability/LAB 01 - File Path Transversal>) | Path Traversal | Apprentice |
| 02 | [Unprotected admin functionality](<Server-Side Vulnerability/LAB 02 - Access Control - Unprotected admin functionality>) | Access Control | Apprentice |
| 03 | [Unprotected admin functionality with unpredictable URL](<Server-Side Vulnerability/LAB 03 - Unprotected admin functionality with unpredictable URL>) | Access Control | Apprentice |
| 04 | [User role controlled by request parameter](<Server-Side Vulnerability/LAB 04 - User role controlled by request parameter>) | Access Control | Apprentice |
| 05 | [User ID controlled by request parameter, with unpredictable user IDs](<Server-Side Vulnerability/LAB 05 - User ID controlled by request parameter, with unpredictable user IDs>) | Access Control | Apprentice |
| 06 | [User ID controlled by request parameter with password disclosure](<Server-Side Vulnerability/LAB 06 - User ID controlled by request parameter with password disclosure>) | Access Control | Apprentice |
| 07 | [Username enumeration via different responses](<Server-Side Vulnerability/LAB 07 - Username enumeration via different responses>) | Authentication | Apprentice |
| 08 | [Simple 2FA bypass](<Server-Side Vulnerability/LAB 08 - Simple 2fa bypass>) | Authentication | Apprentice |
| 09 | [Basic SSRF against the local server](<Server-Side Vulnerability/LAB 09 - Basic SSRF against the local server>) | SSRF | Apprentice |
| 10 | [Basic SSRF against another back-end system](<Server-Side Vulnerability/LAB 10 - Basic SSRF against another back-end system>) | SSRF | Apprentice |
| 11 | [Remote code execution via web shell upload](<Server-Side Vulnerability/LAB 11 - Remote code execution via web shell upload>) | File Upload | Apprentice |
| 12 | [Web shell upload via Content-Type restriction bypass](<Server-Side Vulnerability/LAB 12 - Web shell upload via Content-Type restriction bypass>) | File Upload | Apprentice |
| 13 | [OS command injection, simple case](<Server-Side Vulnerability/LAB 13 - OS command injection, simple case>) | OS Command Injection | Apprentice |
| 14 | [SQL injection — retrieval of hidden data](<Server-Side Vulnerability/LAB 14 - SQL injection vulnerability in WHERE clause allowing retrieval of hidden data>) | SQL Injection | Apprentice |
| 15 | [SQL injection — login bypass](<Server-Side Vulnerability/LAB 15 - SQL injection vulnerability allowing login bypass>) | SQL Injection | Apprentice |

---

## 🧩 Categories covered

- **Path Traversal** — reading arbitrary server files via manipulated file paths
- **Access Control** — privilege escalation through unprotected/predictable admin endpoints and parameter tampering
- **Authentication** — username enumeration and 2FA logic flaws
- **SSRF (Server-Side Request Forgery)** — forcing the server to make unintended requests to internal/back-end systems
- **File Upload Vulnerabilities** — achieving remote code execution via unrestricted or improperly validated file uploads
- **OS Command Injection** — executing arbitrary system commands through unsanitized input
- **SQL Injection** — bypassing authentication and extracting hidden data via unsanitized queries

## 🛠️ Methodology

Each write-up follows the same approach:
1. Identify the vulnerable request using Burp Suite's **Proxy** history
2. Send the request to **Repeater** for manipulation
3. Iteratively craft and test payloads
4. Document the working payload, server response, and solving condition
5. Capture screenshots as supporting evidence

## 📁 Structure

```
Server-Side Vulnerability/
├── LAB 01 - File Path Traversal/
│   ├── analysis.md       ← write-up: request/response + payload walkthrough
│   └── images/           ← supporting screenshots
├── LAB 02 - ...
└── ...
```

## ⚠️ Scope note

All labs were completed on PortSwigger's own disposable, intentionally vulnerable training instances provided for this purpose — no real-world systems were targeted. Session identifiers visible in captured requests belong to these temporary lab instances and expire shortly after each session.

---

📫 [LinkedIn](https://www.linkedin.com/in/muhammad-sarwar14) · [GitHub](https://github.com/Prototype-113322)
