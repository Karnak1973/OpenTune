## 2025-03-28 - Add Screen Reader Label for Context Menus
**Learning:** Found multiple instances where the generic `R.drawable.more_vert` (More options) context menu icon buttons were entirely hidden from screen readers because they passed `contentDescription = null` to the `Icon()` component inside an `IconButton`.
**Action:** Always provide an explicit string resource, like `stringResource(R.string.more_options)`, instead of `null` to `Icon()` components representing an actionable context menu that are nested inside generic containers without their own accessible labels.
