## 2024-05-24 - Add contentDescription for more options icons
**Learning:** Discovered missing accessibility labels for 'more options' vertical ellipsis icons in library components. Screen readers would not announce the action properly because `contentDescription` was `null`.
**Action:** Used `stringResource(R.string.more_options_content_desc)` for `contentDescription` instead of `null` on interactive `IconButton` inner `Icon` components to ensure accessibility.
