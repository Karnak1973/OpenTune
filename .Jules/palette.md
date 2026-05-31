## 2024-05-14 - Accessibility labels for Jetpack Compose TopAppBar Navigation Icons
**Learning:** In OpenTune, navigation actions inside `TopAppBar` and other dynamic interactive elements (like search or favorite toggles) often omit `contentDescription` or set it to `null`.
**Action:** When working on Compose UI accessibility, proactively check for `contentDescription = null` on interactive `Icon` elements and replace them with contextual string resources based on the component's state (e.g., `stringResource(if (isBackIcon) R.string.back else R.string.search)`).
