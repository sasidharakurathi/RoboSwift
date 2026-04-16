## 2024-04-16 - Tauri Content Security Policy Missing
**Vulnerability:** The application was missing a Content Security Policy (CSP) in `tauri.conf.json`, using `"csp": null`.
**Learning:** This exposes the application to Cross-Site Scripting (XSS) attacks. Even in desktop applications, defense-in-depth is essential. A strict CSP prevents unauthorized scripts from executing or communicating with unauthorized endpoints.
**Prevention:** Always define a strict CSP for Tauri applications. Allow only necessary sources (e.g., `'self'`, `ipc:`, specific fonts/styles) and restrict `default-src` to `'self'`.
