## 2024-04-09 - Accessible Form Controls and Decorative Icons
**Learning:** Using `htmlFor` bindings and `aria-hidden` properly ensures screen readers correctly parse context, while visual styles remain unchanged. This provides high impact accessibility with low visual risk.
**Action:** Always bind labels to inputs and hide decorative ligature icons (`aria-hidden="true"`) to prevent screen readers from reading arbitrary ligatures out of context.
