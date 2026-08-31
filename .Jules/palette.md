## 2024-11-20 - Adding contentDescription to common SortHeader toggle
**Learning:** Reusable UI components for basic interactions like toggling sort directions (e.g. `SortHeader` -> `ResizableIconButton`) lack `contentDescription` propagation. They default to null, causing screen readers to skip vital state indicators (like ascending/descending arrows).
**Action:** When inspecting common UI components for a11y, check if the underlying generic component (like `ResizableIconButton`) accepts an optional `contentDescription` and pass down a localized description to surface critical UI state.
