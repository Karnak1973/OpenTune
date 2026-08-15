## 2024-08-15 - Expose accessibility parameter for custom FloatingActionButton components
**Learning:** Custom components like `HideOnScrollFAB` in this Android Jetpack Compose app lacked an exposed `contentDescription` parameter for their inner `Icon`, leaving them inaccessible to screen readers.
**Action:** Expose an optional `contentDescription: String? = null` parameter in custom icon wrapper components and pass localized string resources from all call sites.
