## 2024-04-14 - Missing Content Security Policy
**Vulnerability:** The Tauri application was configured with `"csp": null` in `tauri.conf.json`, disabling Content Security Policy protections against Cross-Site Scripting (XSS).
**Learning:** It existed likely to bypass initial setup friction with Vite's development server (which requires inline scripts/styles and WebSocket connections).
**Prevention:** Always define a strict CSP tailored for both dev and production, explicitly allowing necessary schemes like `ipc:` and dev websockets rather than disabling CSP entirely.
