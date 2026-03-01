# Palette's Journal

## 2025-03-01 - Add ARIA labels to Player controls
**Learning:** Found that many core interactive icons (Like, Download, Play, Skip) in the main player screen (`Player.kt`) lacked accessibility labels (`contentDescription = null`). This makes the primary interaction points invisible to screen readers. In Compose, standard `<Icon>` or `<Image>` modifiers inside clickable boxes must use `contentDescription` for a11y, rather than standard `aria-label` like in web.
**Action:** Always provide meaningful `contentDescription` string resources for icon-only buttons in Compose layouts to ensure keyboard navigation and screen readers correctly identify actions.
