## 2024-09-10 - Add Content Description for Sort Toggles

**Learning:** Reusable Compose components in OpenTune like `ResizableIconButton` may default `contentDescription` to null without exposing it as an argument, making interactive UI elements (like sort order toggle buttons) inaccessible to screen readers.

**Action:** When updating Jetpack Compose UI accessibility, always trace reusable component signatures. Extend them (e.g., add `contentDescription: String? = null`) so that call sites (like `SortHeader`) can inject localized string resources, properly associating ARIA-equivalent roles for screen reader announcements.
