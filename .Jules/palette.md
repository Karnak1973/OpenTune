## 2024-05-14 - Interactive Elements Need Meaningful Content Descriptions
**Learning:** Found multiple instances where interactive icons (e.g., arrow_back, search, more_vert, selection toggles) had `contentDescription = null`. This causes screen readers to announce nothing useful, making the application inaccessible for visually impaired users.
**Action:** Replaced `contentDescription = null` with appropriate `stringResource()` calls for interactive elements to provide meaningful context to screen readers.
