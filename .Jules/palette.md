## 2024-07-09 - Add Accessibility to Back Navigation
**Learning:** Screen readers cannot interpret generic navigation intent without specific content descriptions. Explicitly assigning `stringResource(R.string.back)` to back arrows dramatically improves the app's accessible navigation experience.
**Action:** Always add semantic labels to navigation icons using the appropriate localized string.
