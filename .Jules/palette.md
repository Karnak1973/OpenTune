## 2025-06-01 - Dynamic selection icon accessibility
**Learning:** Found that the 'Select All'/'Deselect All' toggle icons lack content descriptions, creating an accessibility barrier for screen readers. Using a dynamic `stringResource(if (condition) R.string.deselect_all else R.string.select_all)` solves this effectively.
**Action:** Always verify action icons in multi-select flows have accurate and dynamic content descriptions strings, rather than being left as null.
