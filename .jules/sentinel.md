## 2026-04-18 - Missing Content Security Policy (CSP)
**Vulnerability:** The Tauri application was configured with `"csp": null` in `tauri.conf.json`, disabling the Content Security Policy.
**Learning:** This exposes the application to severe Cross-Site Scripting (XSS) risks. Even in a desktop app, a strict CSP is necessary to restrict external connections and inline scripts.
**Prevention:** Always enforce a strict CSP (`default-src 'self'`, etc.) and explicitly whitelist required domains/schemes (e.g., `ipc:`, `ws://localhost:5173` for Vite dev server).
