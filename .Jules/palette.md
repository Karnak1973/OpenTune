## 2024-04-20 - Add contentDescription for More Options icons
**Learning:** Found a recurring accessibility issue where "More options" vertical ellipsis icons (`R.drawable.more_vert`) lack proper `contentDescription` for screen readers, often being set to `null` across many files despite `R.string.more_options_content_desc` being defined in `strings.xml`.
**Action:** Need to replace `contentDescription = null` with `contentDescription = stringResource(R.string.more_options_content_desc)` for all `more_vert` icons wrapped in buttons.
