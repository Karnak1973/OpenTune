## 2024-07-17 - Add ARIA Labels to Icon-only Buttons
**Learning:** Found multiple instances where `contentDescription = null` is used for action icons in TopAppBar actions (e.g., Search), which breaks screen reader accessibility by leaving icon-only buttons unlabelled.
**Action:** When implementing TopAppBar actions using `R.drawable.search`, always ensure `contentDescription = stringResource(R.string.search)` is used instead of `null`.
