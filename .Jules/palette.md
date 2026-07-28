## 2024-07-28 - ResizableIconButton contentDescription

**Learning:** Custom interactive components like `ResizableIconButton` in OpenTune were hardcoding `contentDescription = null` for their inner Image elements, making them inaccessible to screen readers, especially at critical interactive call sites like the SortHeader sort direction toggle.
**Action:** Always expose an optional `contentDescription: String? = null` parameter in custom Compose wrappers (placed immediately after `modifier`) and pass it to the underlying `Image`/`Icon`. Ensure at least one call site (like `SortHeader`) provides a dynamic, localized string resource (e.g., `R.string.sort_descending` / `R.string.sort_ascending`) to make the interaction meaningful.
