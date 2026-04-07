## 2025-02-14 - Unrestricted Content Security Policy (CSP) in Tauri
**Vulnerability:** The application had CSP completely disabled (`"csp": null`) in `tauri.conf.json`.
**Learning:** Disabling CSP entirely removes a critical layer of defense against Cross-Site Scripting (XSS), allowing any injected script to execute or exfiltrate data without restriction.
**Prevention:** Always enforce a strict CSP that explicitly whitelists only necessary origins (e.g., `ipc:`, `ws://localhost:5173`, required CDNs) and avoids wildcards or total disablement (`null`).
