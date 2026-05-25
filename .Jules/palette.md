
## 2024-05-18 - Improve accessibility for 'More options' interactive icons
**Learning:** `contentDescription = null` is often inappropriately used across lists and grids for interactive "More options" icon buttons (`R.drawable.more_vert`) in OpenTune UI components, which significantly degrades screen reader accessibility by providing no contextual information to visually impaired users.
**Action:** When working on OpenTune Compose components that contain 'More options' or similar actionable icons within lists or app bars, always ensure a descriptive string resource (e.g., `stringResource(R.string.more_options_content_desc)`) is provided to `contentDescription` instead of `null`.
