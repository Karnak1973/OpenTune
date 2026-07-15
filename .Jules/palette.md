## 2024-07-15 - Add ARIA Labels to Icon-only Action Buttons
**Learning:** Screen readers were announcing "Unlabeled button" for common actions like "Next" and "More options" because icon components were using `contentDescription = null`. This creates a confusing experience for visually impaired users trying to navigate the app.
**Action:** Always provide meaningful string resources like `stringResource(R.string.next_action)` or `stringResource(R.string.more_options_content_desc)` for interactive, actionable icons.
