## 2024-05-24 - Dynamic Content Descriptions for Interactive Icons
**Learning:** For interactive toggle icons in a TopAppBar, accessibility is improved when `contentDescription` correctly reflects the active state dynamically (e.g. `if (selection) R.string.close else R.string.back`) instead of being hardcoded to `null`.
**Action:** Always verify that interactive icon components specify descriptive string resources for accessibility instead of using `null`, conditionally setting them if the icon changes.
