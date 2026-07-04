## 2024-07-04 - Screen Reader Support for Back Navigation Icons
**Learning:** In OpenTune UI components, back navigation icons (e.g., `R.drawable.arrow_back` in TopAppBar) often have `contentDescription = null`. This causes screen readers to skip announcing the "Back" action, reducing accessibility for visually impaired users.
**Action:** Use `stringResource(R.string.back)` for the `contentDescription` of `R.drawable.arrow_back` navigation icons instead of leaving it null to ensure screen reader accessibility. Ensure `androidx.compose.ui.res.stringResource` is imported.
