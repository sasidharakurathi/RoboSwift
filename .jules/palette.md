## 2024-04-07 - Accessible Custom Inputs
**Learning:** Visual toggle buttons (like execution flags) must use the `aria-pressed` attribute to maintain structural relationships and properly communicate their state to screen readers. Furthermore, when using custom styled `<label>` and `<input>` elements, they need explicit `htmlFor` and `id` mappings as they lose implied relationships if not structured via nesting.
**Action:** Always add `aria-pressed={isActive}` on toggleable buttons and confirm that every form `<label>` has an `htmlFor` matching its corresponding input's `id`.
