## 2024-05-20 - Null ContentDescription wrapper pattern
**Learning:** Custom interactive Jetpack Compose wrappers (like ResizableIconButton) frequently hardcode `contentDescription = null` on their underlying Image elements, stripping screen reader context from all call sites.
**Action:** When auditing custom Compose components, ensure they expose an optional `contentDescription: String? = null` parameter to allow contextual accessibility strings.
