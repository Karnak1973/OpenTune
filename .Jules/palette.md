
## 2024-05-18 - Dynamic Accessibility Labels on Toggle Icons
**Learning:** Hardcoded null `contentDescription` on resizable and reusable icons like `ResizableIconButton` prevent dynamic screen reader announcements for complex state-driven components like `SortHeader`, degrading accessibility.
**Action:** When creating reusable interactive components in Jetpack Compose, always expose a `contentDescription: String? = null` parameter (placed after `modifier`). Call sites should then pass dynamic content descriptions using `stringResource` when rendering stateful toggle icons.
