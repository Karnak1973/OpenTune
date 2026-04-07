## 2026-04-07 - [Library 'More options' accessibility]
**Learning:** The 'More options' menu (vertical ellipsis) is heavily used across different views in Jetpack Compose, but inside `Library.kt`, the `IconButton` elements were passing `contentDescription = null` to their inner `Icon`s, leaving them completely unannounced by screen readers.
**Action:** Found existing `R.string.more_options` and properly applied it using `stringResource` to all instances in `Library.kt`. This is a crucial pattern for icon-only action buttons in Compose list items.
