## 2024-05-18 - Missing content descriptions in reusable components
**Learning:** Reusable Compose components in OpenTune often hardcode `contentDescription = null`, preventing localized accessibility labels.
**Action:** Expose an optional `contentDescription` parameter and update call sites (like `SortHeader`) with corresponding localized string resources.
