## 2024-04-24 - Enforce Strict Content Security Policy (CSP)
**Vulnerability:** The application was missing a Content Security Policy (CSP), leaving it vulnerable to Cross-Site Scripting (XSS).
**Learning:** Tauri applications must define a strict CSP in tauri.conf.json to mitigate XSS attacks.
**Prevention:** Always define a strict CSP with default-src 'none' and explicitly allow only necessary resources.
