
## 2025-02-17 - Added contentDescription to ResizableIconButton
**Learning:** Reusable Compose components wrapping an Image/Icon often swallow accessibility properties. If they lack a `contentDescription` parameter, any usage throughout the app becomes inaccessible to screen readers.
**Action:** When adding accessibility properties, modify the reusable wrapper component directly to accept the `contentDescription` parameter (with a `null` default) to ensure proper screen reader announcements on interactive components. For interactive elements with `clickable`, pass the `contentDescription` string to `onClickLabel` inside `clickable(...)` modifier for accurate announcements.
