## 2024-04-08 - Accessible SearchBar Icons
**Learning:** In dynamic components like a `SearchBar` where icons change based on state (e.g., from 'Search' to 'Back', or appearing/disappearing 'Clear' buttons), leaving `contentDescription = null` hides these state changes from screen readers.
**Action:** Always ensure dynamic icons have dynamic `contentDescription` properties utilizing `stringResource` to communicate their current function to screen readers.
