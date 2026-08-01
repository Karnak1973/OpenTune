## 2024-08-01 - Missing Accessibility Attributes in Jetpack Compose Wrappers
**Learning:** Custom interactive Jetpack Compose wrappers (like `ResizableIconButton`) often omit `contentDescription` mappings, hardcoding `null` on internal `<Image>`/`<Icon>` components. This breaks accessibility for all usages across the app.
**Action:** Always expose an optional `contentDescription: String? = null` parameter in UI wrapper components and pass it down to inner elements, updating key call sites with appropriate string resources (e.g., dynamic descriptions for sort toggles).
