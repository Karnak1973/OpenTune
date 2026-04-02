## 2024-05-24 - Accessibility labels for custom icon buttons
**Learning:** Custom Jetpack Compose wrapper components for Icons, like `ResizableIconButton`, often omit accessibility parameters (like `contentDescription`), resulting in completely unlabelled buttons for screen readers.
**Action:** Always expose a `contentDescription: String? = null` parameter on custom icon wrappers. Crucially, pass it to the `onClickLabel` of the `.clickable` modifier rather than the inner `Image`'s `contentDescription` to prevent double announcements.
