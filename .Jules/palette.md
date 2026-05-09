## 2024-12-05 - Accessibility on Interactive Icons
**Learning:** Found interactive `Icon` elements wrapped in `.clickable` or `IconButton` containers using `contentDescription = null`. This causes screen readers to read generic actionable states rather than the specific action description.
**Action:** Replace `contentDescription = null` with explicit `stringResource` values corresponding to the action (e.g. `R.string.more_options_content_desc` for `R.drawable.more_vert`).
