## 2024-05-24 - Exposed contentDescription on ResizableIconButton
**Learning:** Custom interactive Jetpack Compose wrappers (like `ResizableIconButton`) were dropping accessibility support by hardcoding `contentDescription = null` in the underlying `Image`.
**Action:** Always expose an optional `contentDescription: String? = null` parameter in custom Compose UI components so they can be properly announced by screen readers when used interactively.
