## 2025-01-28 - Tauri IPC Frontend Throttling
**Learning:** High-frequency Tauri events (like file transfer ticks) sent from a backend loop without batching can cause significant UI lag or trapped buffers if the React frontend re-renders for every single event.
**Action:** Always batch high-frequency IPC events on the frontend using a `useRef` buffer and process them with a `setInterval` (e.g. 100ms) to throttle state updates and keep the React UI responsive.
