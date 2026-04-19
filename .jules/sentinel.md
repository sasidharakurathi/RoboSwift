## 2024-05-24 - Missing Content Security Policy (CSP)
**Vulnerability:** The Tauri application configuration (`src-tauri/tauri.conf.json`) had `csp` explicitly set to `null`, meaning no Content Security Policy was enforced. This left the application vulnerable to Cross-Site Scripting (XSS) attacks.
**Learning:** By default, if CSP is null, Tauri doesn't enforce any content restrictions, making the application susceptible to injecting malicious scripts or loading unauthorized external resources.
**Prevention:** Always enforce a strict CSP in `tauri.conf.json`. For development with Vite, ensure `ws://localhost:5173` is allowed, along with `ipc:` for Tauri commands. Allow external resources only from trusted domains (like Google Fonts).
