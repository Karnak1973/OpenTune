
## 2026-05-20 - Dynamic contentDescription for toggles
**Learning:** In Compose, when a toggle button switches state (e.g., sort ascending/descending), hardcoding `contentDescription = null` or a static string makes it inaccessible to screen readers. The `contentDescription` must dynamically update based on the state variable to announce the *current* state.
**Action:** When building or updating toggle components (like `ResizableIconButton` or `SortHeader`), ensure the component accepts a dynamic `contentDescription` parameter and passes it to the underlying `Image` or `Icon`, resolving the string based on the active state.
