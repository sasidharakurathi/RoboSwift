## 2025-04-09 - [Enforce Strict Content Security Policy]
**Vulnerability:** The application had Content Security Policy disabled (`"csp": null`) in `tauri.conf.json`.
**Learning:** Modern desktop wrappers like Tauri use web views and are thus susceptible to Cross-Site Scripting (XSS) attacks if CSP is not strictly defined, even if the application is desktop-only.
**Prevention:** Ensure a strict CSP string is always provided in `tauri.conf.json`, allowing only expected sources like `ipc:` for Tauri IPC and specific domains for external resources, never setting it to `null`.
