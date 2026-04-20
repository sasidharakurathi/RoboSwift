## 2024-04-20 - Batching High-Frequency Tauri IPC Events
**Learning:** In Tauri applications, high-frequency IPC events (like file transfer ticks) can cause severe frontend performance issues due to excessive React re-renders.
**Action:** Use a `useRef` buffer to accumulate incoming events and a `setInterval` to batch and flush state updates to the UI at a controlled rate (e.g., 100ms). Always ensure the buffer is fully flushed upon receiving a completion event to avoid dropping final state updates.
