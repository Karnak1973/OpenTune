
## 2024-05-30 - Added missing content descriptions to MainActivity TopAppBar icons
**Learning:** Found an accessibility issue pattern in OpenTune's Compose TopAppBar where `contentDescription` is often hardcoded to `null` on `Icon` and `Image` elements even when they represent meaningful actions (like the app logo, back navigation, and search/close actions).
**Action:** Replaced `null` with appropriate `stringResource(R.string.*)` values for better screen reader support. Used a local variable `isBackIcon` to dynamically assign the correct string resource (Back or Search) matching the currently displayed icon. Always check top-level navigation components for missing content descriptions.
