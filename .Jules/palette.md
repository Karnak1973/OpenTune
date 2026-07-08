## 2024-07-08 - Added accessibility labels in LocalSearchScreen
**Learning:** Found multiple instances where `contentDescription = null` was used for actionable icons (like `navigate_next` and `more_vert`) in `LocalSearchScreen.kt`, causing accessibility issues for screen readers.
**Action:** Replace `contentDescription = null` with appropriate string resources (e.g., `stringResource(R.string.next_action)` and `stringResource(R.string.more_options_content_desc)`).
