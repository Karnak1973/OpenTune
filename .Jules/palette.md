## 2024-05-18 - Exposed contentDescription on ResizableIconButton
**Learning:** Reusable interactive components like ResizableIconButton must not hardcode their inner Image contentDescription to null. It severely breaks screen reader accessibility for icon-only action triggers across the app.
**Action:** Expose an optional contentDescription: String? = null parameter on all interactive wrappers to allow callers (e.g., SortHeader) to provide localized accessibility labels.
