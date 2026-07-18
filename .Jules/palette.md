## 2024-07-18 - Missing content description for navigation icons
**Learning:** Found an accessibility issue pattern in the app's components where navigation icons like `R.drawable.navigate_next` are missing content descriptions, which makes them inaccessible to screen readers.
**Action:** Always verify that interactive icons or icons that convey meaning have appropriate content descriptions for screen reader accessibility, using `stringResource` when possible.
