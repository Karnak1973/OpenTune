## 2024-08-08 - Added Accessible Descriptions to Reusable Icon Components
**Learning:** Custom interactive Jetpack Compose wrappers like `ResizableIconButton` should expose an optional `contentDescription` parameter instead of hardcoding `null`, so that their call sites can provide meaningful accessibility strings to screen readers.
**Action:** Ensure all reusable icon wrappers accept a `contentDescription: String? = null` parameter and use dynamic string resources at their call sites based on state.
