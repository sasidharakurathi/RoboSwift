## 2024-04-12 - IPC Event Batching Pattern
**Learning:** High-frequency IPC events (like file transfer logs) cause excessive React re-renders, blocking the main thread. Batching them within a frontend `setInterval` using `useRef` as a buffer significantly improves performance.
**Action:** When handling stream-like data from Tauri, buffer events in a `useRef` and flush them via a controlled interval (e.g., 100ms) rather than updating state on every single event.
