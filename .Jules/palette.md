## 2024-05-24 - Dynamic accessibility logic in Jetpack Compose
**Learning:** When using interactive TopAppBar components with swapping icon assets (e.g. back/search toggle), it's important to align the `contentDescription` string resource logic exactly with the `painterResource` logic to ensure dynamic state accessibility.
**Action:** Always verify dynamic icon logic and replicate the conditional state in the `contentDescription` property.
