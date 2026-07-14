## 2024-07-14 - Accessibility parameter in wrapper components
**Learning:** Hardcoded contentDescription = null in custom interactive Compose wrappers (like ResizableIconButton) prevents adding accessibility labels at the call site, breaking screen reader accessibility for those components.
**Action:** Always expose an optional contentDescription: String? = null parameter in custom Compose interactive wrappers and pass it down to the underlying Image or Icon.
