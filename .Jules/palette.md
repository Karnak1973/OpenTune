## 2024-05-19 - Accessible Reusable Icons
**Learning:** Reusable icon wrappers like `ResizableIconButton` should not hardcode `contentDescription = null`. This completely hides interactive UI elements from screen readers.
**Action:** Expose `contentDescription: String? = null` parameter in generic Composable wrappers to allow parent components to supply proper localized accessibility strings, especially for interactive elements like sorting arrows.
