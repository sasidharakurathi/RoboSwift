## 2025-04-10 - Tauri IPC Event Batching in React
**Learning:** High-frequency Tauri IPC events (like file transfer progress ticks) can easily overwhelm React's rendering lifecycle if state is updated on every tick, causing significant UI lag and main-thread blocking.
**Action:** Always batch high-frequency IPC events using a `useRef` buffer and a `setInterval` (e.g., 100ms) to throttle state updates to a manageable frame rate (e.g., 10fps), ensuring to drain the buffer and handle race conditions on completion.
