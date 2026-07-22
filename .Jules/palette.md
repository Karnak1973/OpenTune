
## 2024-05-16 - [Add content description to sort order toggle]
**Learning:** Reusable components like `ResizableIconButton` should expose a `contentDescription` parameter to allow parent components to provide context-specific accessibility descriptions, especially for dynamic state toggles (like sort ascending/descending) where the meaning of the icon changes based on state.
**Action:** When creating or modifying generic UI wrappers for images or icons in Compose, always include an optional `contentDescription: String? = null` parameter (placed after `modifier`) and pass it down to the underlying `Image`/`Icon` element. For toggle buttons, use dynamic `stringResource` based on the toggle state to accurately reflect the current action.
