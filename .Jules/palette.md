## 2024-05-18 - Accessibility on SortHeader icon
**Learning:** Found that ResizableIconButton inside `SortHeader.kt` does not have a `contentDescription`. The icon toggles between `arrow_downward` and `arrow_upward` for sorting descending/ascending. `ResizableIconButton` itself hardcodes `contentDescription = null` internally.
**Action:** Need to expose a `contentDescription` parameter on `ResizableIconButton` and pass the correct string resource down to the inner `Image`. Then in `SortHeader.kt` we can use a dynamic string resource for sort ascending / descending.
