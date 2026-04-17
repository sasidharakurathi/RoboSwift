## 2024-04-16 - Missing Content Security Policy (CSP) in Tauri
**Vulnerability:** The `tauri.conf.json` file had the `security.csp` field explicitly set to `null`. This disabled the default Content Security Policy for the Tauri application.
**Learning:** Setting CSP to `null` exposes the application to severe Cross-Site Scripting (XSS) risks, allowing any potentially injected script to run without origin restrictions.
**Prevention:** Always define a strict CSP for Tauri applications. Ensure `default-src` is restricted (e.g., `'self' ipc: ws://localhost:5173`) and avoid broad allowances unless necessary for development workflows.
