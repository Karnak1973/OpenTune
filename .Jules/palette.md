## 2025-01-28 - ResizableIconButton Accessibility
**Learning:** Custom interactive Jetpack Compose wrappers like `ResizableIconButton` that hardcode `contentDescription = null` for their underlying `Image` elements break screen reader accessibility.
**Action:** Expose an optional `contentDescription: String? = null` parameter in the custom wrapper and pass it to the underlying `Image`/`Icon` elements.
