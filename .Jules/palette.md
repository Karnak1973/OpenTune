## 2024-05-24 - Accessibility improvements for Compose icons
**Learning:** In OpenTune app, `contentDescription = null` was extensively used for interactive TopAppBar and ListItem icons. When state-dependent icons are used (e.g. Back/Close toggle), dynamically computing the string resource for the description provides a significantly better screen reader experience.
**Action:** When updating contentDescriptions for interactive icons in Compose, always ensure to handle different states dynamically and properly resolve to the app's string resources.
