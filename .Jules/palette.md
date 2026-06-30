## 2024-05-27 - Pass contentDescription to interactive components
**Learning:** When creating custom wrappers around interactive components like Image or Icon (e.g., ResizableIconButton), hardcoding `contentDescription = null` breaks accessibility for interactive states like sorting toggles.
**Action:** Always expose a `contentDescription` parameter on custom interactive component wrappers and pass it down to the underlying graphical element to ensure dynamic states can be properly announced to screen readers.
