## 2024-05-16 - Prevent double announcement in wrapper components
**Learning:** In Jetpack Compose, accessibility announcements for clickable wrappers should be handled via the `onClickLabel` of the `clickable` modifier, leaving the internal `Image`'s `contentDescription` as `null` to avoid double announcements by screen readers.
**Action:** Always add a `contentDescription: String? = null` parameter to reusable Compose wrapper components (like `ResizableIconButton`) and apply it specifically to the `.clickable(onClickLabel = contentDescription)` modifier rather than the inner visual element.
