## 2024-05-18 - Exposed Accessibility Properties on Custom Icons
**Learning:** In OpenTune, custom interactive Jetpack Compose wrappers like `ResizableIconButton` default `contentDescription` to `null`. This breaks screen reader functionality.
**Action:** Always expose an optional `contentDescription: String? = null` parameter right after `modifier` on custom icon wrappers and update call sites to use dynamic strings for toggles.
