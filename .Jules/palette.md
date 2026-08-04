## 2024-05-15 - [Add contentDescription to custom wrappers]
**Learning:** In OpenTune, custom interactive Jetpack Compose wrappers like `ResizableIconButton` were missing an optional `contentDescription` parameter, breaking screen reader accessibility by hardcoding `null` in the underlying `Image`.
**Action:** Expose an optional `contentDescription: String? = null` parameter in custom wrappers and pass it to underlying elements, and ensure call sites use appropriate localized strings.
