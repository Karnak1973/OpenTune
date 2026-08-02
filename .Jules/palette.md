## 2024-05-24 - Pass contentDescription through custom compose wrappers
**Learning:** Custom interactive Jetpack Compose wrappers like `ResizableIconButton` must expose a `contentDescription` parameter to their inner `Image` or `Icon` to support screen readers, rather than hardcoding it to `null`.
**Action:** When creating reusable UI components, always include an optional `contentDescription: String? = null` parameter right after `modifier` and pass it down to inner elements.
