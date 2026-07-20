## 2024-07-20 - Custom Compose Components Accessibility
**Learning:** Custom interactive Jetpack Compose wrappers like `ResizableIconButton` often omit `contentDescription` entirely, breaking screen reader accessibility for all their usages.
**Action:** Always expose an optional `contentDescription: String? = null` parameter in custom Compose interactive wrappers and pass it down to the underlying `Image` or `Icon` elements, then update call sites to use localized strings.
