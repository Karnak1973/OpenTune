## 2024-09-17 - Missing Content Descriptions in Interactive UI Components
**Learning:** Custom UI components like `ResizableIconButton` often omit basic accessibility properties (`contentDescription = null`) by default, rendering them invisible to screen readers when used for interactive toggles (like the sort ascending/descending toggle in `SortHeader`).
**Action:** Always ensure that custom button or icon components accept a `contentDescription` parameter and pass it down to the underlying `Image`/`Icon` element.
