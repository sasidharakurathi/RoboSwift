## 2023-10-27 - Batching high-frequency IPC events on the frontend
**Learning:** In a Tauri app, piping high-frequency events (like stdout from a fast CLI tool) directly into React state updates creates massive lag and blocks the main UI thread, even if individual events are small.
**Action:** Instead of dispatching state updates per event, push incoming events into a `useRef` array, and process the array on a `setInterval` (e.g. 100ms) to update state in a single batch.

## 2023-10-27 - Pre-computing static data keys
**Learning:** Extracting `Object.keys()` out of the render cycle for static configurations prevents continuous array re-allocations that can add up during fast, high-frequency render passes.
**Action:** Pre-compute keys for static objects like `FLAG_CONFIG` at module level if they are iterated inside render.
