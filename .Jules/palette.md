## 2024-07-11 - Dynamic Accessibility for Custom Components
**Learning:** Hardcoding `contentDescription = null` in generic reusable wrappers like `ResizableIconButton` causes cascading accessibility failures in Android Compose, silently breaking screen reader support for sort toggles and similar actions.
**Action:** Always expose an optional `contentDescription: String? = null` parameter in custom icon wrapper composables and provide dynamic descriptions (e.g., sort ascending vs descending) at the call site.
