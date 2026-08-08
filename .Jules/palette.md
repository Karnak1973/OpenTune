
## 2024-08-08 - Accessible Custom Wrappers
**Learning:** Custom Jetpack Compose wrappers around interactive elements (like `ResizableIconButton` around `Image`) must propagate `contentDescription` parameters to their children. Hardcoding `null` at the wrapper's inner components silently breaks screen reader accessibility for all call sites.
**Action:** Always expose an optional `contentDescription: String? = null` (placed immediately after `modifier`) in custom interactive UI wrappers and pass it down to the underlying `Image`/`Icon` elements.
