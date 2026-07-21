
## 2026-07-21 - Accessible custom Jetpack Compose interactive wrappers
**Learning:** Hardcoded `null` content descriptions in reusable custom Compose wrappers like `ResizableIconButton` create accessibility gaps across the app by preventing call sites from providing screen reader context.
**Action:** Always expose an optional `contentDescription: String? = null` parameter (placed after `modifier`) in custom interactive UI wrappers to allow call sites to optionally provide accessibility strings, and apply it at call sites like sorting buttons.
