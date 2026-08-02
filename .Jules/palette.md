## 2024-05-18 - Compose Custom Wrapper Accessibility
**Learning:** In OpenTune, custom interactive Jetpack Compose wrappers like `ResizableIconButton` were hardcoding `contentDescription = null` on their inner Image/Icon elements, breaking screen reader accessibility.
**Action:** Always expose an optional `contentDescription: String? = null` parameter on custom UI component signatures (placed right after `modifier`) and pass it down to underlying elements.
