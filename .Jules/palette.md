## 2024-03-24 - Initial Learnings\n**Learning:** Just starting to explore OpenTune.\n**Action:** Looking for accessibility improvements like contentDescriptions.

## 2024-03-24 - Compose Wrapper Accessibility
**Learning:** Custom Jetpack Compose wrapper components for Images/Icons must expose a `contentDescription` parameter to ensure screen readers can announce them. If omitted, the wrapper essentially swallows accessibility properties, making interactive icon buttons invisible to screen readers.
**Action:** When creating or using reusable Compose wrapper components (like `ResizableIconButton`), always expose and populate the `contentDescription` parameter.
