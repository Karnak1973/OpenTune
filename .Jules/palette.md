## 2024-03-12 - Accessibility labels for Jetpack Compose wrappers
**Learning:** Custom wrapper components (like `ResizableIconButton`) in Jetpack Compose swallow the `contentDescription` of internal Image/Icon composables if they hardcode it to `null`.
**Action:** Always expose a `contentDescription: String? = null` parameter in reusable interactive wrapper components and pass it down to their internal visual elements. When these components are used as interactive buttons without text labels, supply meaningful string resources to describe their function for screen readers.
