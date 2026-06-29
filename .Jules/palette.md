## 2024-05-24 - Accessibility for ResizableIconButton and SortHeader
**Learning:** Reusable interactive icon components like `ResizableIconButton` must accept a `contentDescription` parameter to allow consuming screens to provide dynamic accessibility labels (like toggle states). Hardcoding `contentDescription = null` breaks accessibility across the app.
**Action:** Expose `contentDescription: String? = null` in custom Compose icon wrappers and use dynamic `stringResource` based on component state for screen readers.
