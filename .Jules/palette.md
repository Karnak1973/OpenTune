## 2024-07-20 - Adding Accessibility contentDescription to ResizableIconButton

**Learning:** Reusable interactive wrapper components like `ResizableIconButton` that wrap foundational accessibility-aware nodes like `Image` or `Icon` must expose a `contentDescription: String? = null` parameter instead of hardcoding `null`. Otherwise, screen readers will completely ignore these interactive components everywhere they are used.

**Action:** When implementing custom interactive icon buttons or wrappers in Compose, always surface `contentDescription` in the parameter signature and pass it down to the underlying `Icon`/`Image`, then update at least one call site (like `SortHeader`'s direction button) to provide a localized description (e.g., "Sort descending").
