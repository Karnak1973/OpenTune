## 2024-05-24 - Accessibility labels for Close icons in Library Screens
**Learning:** Found multiple instances where the "close" icon (R.drawable.close) inside interactive `FilterChip` and `IconButton` components in Library Screens has `contentDescription = ""` or `contentDescription = null`. This violates accessibility guidelines because screen readers will not announce the action for these interactive elements.
**Action:** Replace `""` and `null` with `stringResource(R.string.close)` for interactive `Icon` components representing a clear or close action.
