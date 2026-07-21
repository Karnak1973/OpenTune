
## 2024-07-21 - [A11y] Screen Reader Accessibility for "More Options" Menus
**Learning:** The `R.drawable.more_vert` icon (More options) is repeatedly used across screens with `contentDescription = null`. This causes screen readers to ignore the button, making it impossible for visually impaired users to access important context menus (like adding to queue or viewing artist).
**Action:** When adding overflow menus using `R.drawable.more_vert`, always use `stringResource(R.string.more_options_content_desc)` instead of `null` for `contentDescription`.
