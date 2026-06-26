
## 2024-06-26 - Added Dynamic Accessibility Descriptions to History Screen Icons
**Learning:** In Jetpack Compose interactive elements (like TopAppBar actions), when a `painterResource` dynamically switches based on a state variable (e.g., `selection`), the `contentDescription` must use an identical matching dynamic condition (e.g., `if (selection) R.string.close else R.string.back`) rather than remaining `null` or a static string, to ensure screen reader announcements accurately reflect the current toggle state.
**Action:** When updating generic `contentDescription = null` properties on Jetpack Compose interactive icons, always check if the icon itself is dynamically rendered based on state and apply the corresponding dynamic condition to the accessibility string resource.
