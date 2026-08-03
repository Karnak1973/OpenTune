## 2025-02-12 - Expose Accessibility Labels in Compose Wrappers
**Learning:** In OpenTune, custom interactive Jetpack Compose wrappers like `ResizableIconButton` need to expose an optional `contentDescription` parameter. Hardcoding `null` in the underlying `Image` elements prevents call sites from passing localized strings, breaking screen reader accessibility.
**Action:** Always provide an optional `contentDescription: String? = null` parameter after the `modifier` in custom Compose UI components, and pass it down to the native image/icon elements.
