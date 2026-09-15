## 2024-05-18 - Missing Accessibility Labels on Standard Action Icons
**Learning:** Common action icons like "More options" (`R.drawable.more_vert`) in interactive button containers frequently have `contentDescription = null` across the OpenTune app, which prevents screen readers from announcing these primary actions to users.
**Action:** When working on Jetpack Compose screens, always inspect `Icon` components nested inside clickable `Box` or `IconButton` containers. Ensure they use `stringResource` with appropriate string keys (e.g., `R.string.more_options`) instead of `null`.
