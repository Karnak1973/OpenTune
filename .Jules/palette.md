## 2024-07-03 - Added missing content description to Player menu icon
**Learning:** Found pattern of using `contentDescription = null` for interactive icon-only buttons (like the more options menu in the Player). Screen readers need context for these controls.
**Action:** Use `stringResource(R.string.more_options_content_desc)` instead of `null` for the More Options menu icon to improve accessibility.
