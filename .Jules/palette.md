## 2024-05-24 - Accessibility for Search Icon in HistoryScreen
**Learning:** Found an interactive search icon in HistoryScreen that had a null content description, which is an accessibility issue for screen readers. Jetpack Compose UI components must provide context when they function as standalone buttons.
**Action:** Replaced `contentDescription = null` with `contentDescription = stringResource(R.string.search)` for search icons to ensure TalkBack users understand the button's purpose. Ensure similar patterns are followed for all icon-only interactive elements.
