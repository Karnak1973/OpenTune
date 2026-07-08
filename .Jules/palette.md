## 2024-07-08 - Accessible ResizableIconButton and SortHeader
**Learning:** Custom Compose icon buttons like `ResizableIconButton` often hardcode `contentDescription = null`, stripping screen reader accessibility from all their usages. Sort toggles frequently lack stateful content descriptions.
**Action:** Ensure custom interactive wrappers expose a `contentDescription` parameter and pass it to the underlying `Image`/`Icon`. Use dynamic string resources (e.g., "Sort ascending" vs "Sort descending") based on the toggle state.
