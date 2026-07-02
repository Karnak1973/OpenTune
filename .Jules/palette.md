## 2024-07-02 - HistoryScreen App Bar A11y
**Learning:** The HistoryScreen TopAppBar has interactive icon buttons (close, select all, more options, search) that dynamically change based on state but are missing screen reader labels. Using string resources mapped to identical condition flows as `painterResource` is a clean way to ensure a11y labels stay in sync with visual states.
**Action:** Replaced `contentDescription = null` with descriptive dynamic string resources in HistoryScreen.kt
