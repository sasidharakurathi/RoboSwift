## 2024-05-24 - Tauri IPC High-Frequency Event Throttling
**Learning:** High-frequency IPC events (like file copy progress ticks) from Rust to React cause significant UI lag due to excessive re-renders if handled individually.
**Action:** Always implement a buffering mechanism (e.g., using `useRef` and `setInterval`) on the frontend to batch process these events and drastically reduce React state updates without losing the latest critical data.
