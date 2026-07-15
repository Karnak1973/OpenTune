## 2024-05-19 - Missing Content Descriptions for Icons
**Learning:** Found multiple instances where interactive or navigation-critical `Icon` elements (like Back or Search) in Jetpack Compose UI components are missing screen reader labels (`contentDescription = null`). This breaks accessibility for visually impaired users.
**Action:** Always provide meaningful `contentDescription` for actionable icons. For dynamic icons (e.g. changing from `arrow_back` to `close` upon selection), use dynamic string resources (e.g. `if (selection) R.string.clear else R.string.back`).
