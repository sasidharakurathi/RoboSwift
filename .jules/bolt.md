## 2024-04-22 - Throttling Tauri IPC Events

**Learning:** When sending high-frequency IPC events from Rust to React (like file progress ticks), updating React state on every single event causes severe render thrashing and UI lag.
**Action:** Use a `useRef` array on the frontend to buffer incoming events, and flush them to state via a `setInterval` loop (e.g. 100ms) to throttle React re-renders.
