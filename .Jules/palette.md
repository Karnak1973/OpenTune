
## 2024-05-15 - Expose contentDescription on custom Compose icon/image wrappers
**Learning:** When building custom Compose wrappers for Images/Icons (like ResizableIconButton), you must expose a `contentDescription` parameter (e.g., `String? = null`) and pass it to the underlying Image component. If you hardcode `contentDescription = null` inside the wrapper, it swallows accessibility properties and prevents call-sites from making the buttons accessible to screen readers.
**Action:** Always ensure custom Image/Icon wrapper components accept a `contentDescription` parameter. When adding this parameter, check existing call-sites (like SortHeader) to make sure they are updated to provide meaningful string resources (from strings.xml) to actually implement the accessibility improvement.
