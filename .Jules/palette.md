## 2024-05-18 - Compose Icon Content Descriptions
**Learning:** In Jetpack Compose, dynamic interactive icons (e.g. Back/Search or Clear) often have `contentDescription = null` set to them by default which hides them from screen readers.
**Action:** When a toggle icon button is used to switch between states or has functional purpose, ensure its `contentDescription` correctly maps to accessibility string resources (e.g. `R.string.back`, `R.string.search`, `R.string.clear`) based on the condition state, extracting logic into a local variable if necessary to avoid code duplication.
