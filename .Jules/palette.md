## 2024-07-12 - Missing deselect_all accessibility string
**Learning:** OpenTune has a `R.string.select` for "Select all" but lacks a corresponding string for "Deselect all", creating an inconsistent accessibility experience when toggling states.
**Action:** Always verify if toggleable accessibility descriptions have matching counterparts for both states, and add missing strings when implementing dynamic `contentDescription` logic.
