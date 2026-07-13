## 2024-05-14 - Fix Accessibility in TopAppBar Actions
**Learning:** Found an accessibility issue pattern where TopAppBar action icons lack `contentDescription`, leading to a poor experience for screen reader users. Specifically in HistoryScreen.kt, interactive navigation and context icons had hardcoded `null` descriptions.
**Action:** Replace `contentDescription = null` with contextually accurate string resources using conditional logic when state changes (e.g., selection mode).
