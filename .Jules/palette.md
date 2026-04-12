## 2024-05-24 - Dynamic Content Descriptions for Top Bar Icons
**Learning:** Icons in dynamic top bars (like SearchBars) that swap between 'Search' and 'Back' or show conditionally often have their `contentDescription` left as `null` by mistake.
**Action:** When creating or modifying dynamic interactive icons, use conditional logic inside `stringResource()` to ensure accurate screen reader announcements based on current state.
