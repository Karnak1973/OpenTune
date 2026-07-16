## 2026-07-16 - Accessible Custom Icon Buttons
**Learning:** Custom interactive Jetpack Compose wrappers like `ResizableIconButton` often hardcode `contentDescription = null` for their underlying elements, which breaks screen reader accessibility by hiding interactive elements from assistive technologies.
**Action:** Expose an optional `contentDescription: String? = null` parameter on custom icon button wrappers (placed after the `modifier` parameter) and pass it through to the underlying `Image`/`Icon`.
