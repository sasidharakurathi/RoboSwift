## 2024-04-24 - Batching High-Frequency Tauri IPC Events
**Learning:** High-frequency events from the Rust backend (e.g., `transfer-tick`) can cause UI lag and extreme thrashing in React by triggering rapid state updates and re-renders.
**Action:** Use a local variable buffer combined with a `setInterval` to batch and throttle state updates on the frontend. Always flush the remaining buffer when the transfer completes to avoid dropping the final state.
