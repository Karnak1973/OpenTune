## 2024-05-23 - Dynamic Content Descriptions for State-Dependent Icons
**Learning:** When interactive icons in Jetpack Compose dynamically switch based on state (e.g., selection mode), their content descriptions must also dynamically switch to maintain accurate screen reader context.
**Action:** Always map dynamic visual icon states (like back/clear or select/deselect) to corresponding dynamic string resources (e.g., `stringResource(if (selection) R.string.clear else R.string.back)`).
