## 2024-08-10 - Add contentDescription to ResizableIconButton
**Learning:** OpenTune uses a custom `ResizableIconButton` wrapper that was hardcoding `contentDescription = null` to its internal `Image` component. This broke accessibility for any screen reader trying to read the action.
**Action:** Updated `ResizableIconButton` to accept an optional `contentDescription: String? = null` parameter, explicitly passing it down. Updated a core call site `SortHeader.kt` to dynamically use "Sort descending" and "Sort ascending" strings from `strings.xml`.
