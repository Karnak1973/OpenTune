## 2024-06-19 - Added ARIA labels to HistoryScreen TopAppBar icons
**Learning:** Found an accessibility issue pattern in Jetpack Compose files where TopAppBar interactive icons (like 'close', 'search', 'more_options') had `contentDescription = null` instead of descriptive accessibility text.
**Action:** Always ensure dynamic state is accounted for when defining content descriptions (e.g., using `stringResource(if (selection) R.string.close else R.string.back)`).
