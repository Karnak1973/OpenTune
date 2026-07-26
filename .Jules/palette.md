## 2024-07-26 - Accessible ResizableIconButton
**Learning:** Custom interactive Jetpack Compose wrappers (like `ResizableIconButton`) should not hardcode `contentDescription = null` on their underlying Image/Icon elements, as this creates blind spots for screen readers on interactive UI.
**Action:** Always expose an optional `contentDescription: String? = null` parameter in the wrapper's signature to allow call sites (like `SortHeader`) to pass accurate accessibility string resources for dynamic states (like sort direction).
