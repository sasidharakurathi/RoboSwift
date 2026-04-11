## 2024-05-18 - Missing Content Security Policy in Tauri Configuration
**Vulnerability:** The application was missing a Content Security Policy (`"csp": null` in `tauri.conf.json`).
**Learning:** This exposes the application to Cross-Site Scripting (XSS) risks, especially since it's a desktop application with backend access.
**Prevention:** Always define a strict CSP for Tauri applications, allowing only necessary sources (e.g., `ipc:`, local development server).
