## 2025-02-18 - Missing content description in ResizableIconButton
**Learning:** Found that custom ResizableIconButton implementations in Jetpack Compose sometimes lack a `contentDescription` parameter, causing screen readers to ignore critical interactive elements like sort toggles.
**Action:** Always verify custom Icon/IconButton components accept and properly pass a `contentDescription` to their underlying `Image` composable to ensure screen reader compatibility for interactive actions.
