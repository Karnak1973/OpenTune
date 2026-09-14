## 2024-05-24 - Add accessible content descriptions to sort toggles

**Learning:** When using standalone icon buttons (e.g. `ResizableIconButton`) in OpenTune UI components, they often lack explicit content descriptions for screen reader accessibility, particularly when they signify changing states like sorting directions. While icons inside menu items with descriptive text can have `contentDescription = null` to avoid redundant announcements, standalone interactive icons need descriptive labels.

**Action:** Add dynamic string resource labels to standalone icon buttons that change state. For example, use `stringResource(if (sortDescending) R.string.sort_descending else R.string.sort_ascending)` for sort direction toggles. Ensure the required string keys are defined in `app/src/main/res/values/strings.xml`.
