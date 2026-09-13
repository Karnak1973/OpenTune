## 2024-05-24 - Content Descriptions for Standalone Search/Close Icons
**Learning:** In Jetpack Compose, while icons within `ListItem` with descriptive text should often have `contentDescription = null` to avoid redundancy, standalone actionable icons like a search bar's "clear text" button must have explicit, localized `contentDescription` properties for screen reader accessibility.
**Action:** Always provide localized `stringResource` values for standalone actionable `IconButton`s in Jetpack Compose, even if they represent common actions like closing or clearing text.
