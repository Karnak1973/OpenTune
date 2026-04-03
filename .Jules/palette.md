## 2024-05-24 - Accessibility for IconButtons
**Learning:** In Jetpack Compose, the `IconButton` container does not inherently expose an accessibility label parameter. Using `contentDescription = null` on the inner `Icon` component leaves the interactive button completely invisible to screen readers.
**Action:** Always provide a meaningful `contentDescription` (e.g., `stringResource(R.string.more_options)`) to the inner `Icon` component when it's wrapped in an `IconButton`.
