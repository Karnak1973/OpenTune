## 2024-07-04 - Dynamic contentDescription for ResizableIconButton

**Learning:** When using custom icon button wrappers like `ResizableIconButton` that don't expose a `contentDescription` parameter, accessibility labels are often hardcoded to `null`. This prevents screen readers from announcing the action of the button, especially for dynamically changing icons like ascending/descending sort toggles.

**Action:** Added a `contentDescription` parameter to `ResizableIconButton` and passed it down to the inner `Image`. Updated `SortHeader` to pass a dynamic `contentDescription` based on the `sortDescending` state using new string resources `R.string.sort_descending` and `R.string.sort_ascending`.
