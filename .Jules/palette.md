## 2024-04-03 - Jetpack Compose Accessibility for Indicators
**Learning:** CircularProgressIndicator components in Jetpack Compose do not inherently provide screen reader announcements (content descriptions), which leaves a blind spot for users when a loading state occurs, particularly for crucial actions like downloading states.
**Action:** Always append `modifier = Modifier.semantics { contentDescription = stringResource(...) }` when using `CircularProgressIndicator` or other visual-only state indicators to ensure loading states are appropriately communicated to screen readers.
