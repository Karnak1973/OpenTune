
## 2024-05-18 - [Add Screen Reader Labels to Media Player]
**Learning:** Native Android Jetpack Compose interactive media controls (Play, Pause, Skip, Like) often use `contentDescription = null`, severely breaking screen reader usability for visually impaired users. Dynamic state icons (e.g., Like vs Remove Like, Play vs Pause) require dynamic contentDescriptions (`stringResource(if (isPlaying) ...)`).
**Action:** When updating accessibility descriptions in Jetpack Compose, ensure missing strings are also added to `strings.xml`. Use dynamic `contentDescription` logic for stateful icons.
