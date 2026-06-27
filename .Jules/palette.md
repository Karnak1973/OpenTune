## 2024-06-27 - Dynamic Accessibility Labels
**Learning:** Interactive toggle icons need dynamic accessibility labels based on component state instead of static `null` descriptions to provide accurate screen reader context.
**Action:** Use `stringResource(if (state) R.string.state_a else R.string.state_b)` for toggle icons instead of `null`.
