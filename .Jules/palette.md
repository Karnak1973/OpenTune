
## 2026-07-20 - Exposing contentDescription in Custom Interactive Wrappers
**Learning:** Hardcoding `contentDescription = null` in custom reusable wrapper components (like `ResizableIconButton`) prevents consuming views from providing localized accessibility context, breaking screen reader compatibility for interactive elements.
**Action:** When creating custom interactive Jetpack Compose wrappers, always expose an optional `contentDescription: String? = null` parameter (placed after `modifier`) and pass it to the underlying `Image`/`Icon` elements.
