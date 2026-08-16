## 2024-05-24 - Exposed dynamic content description to resizable icon buttons
**Learning:** Hardcoded `contentDescription = null` in custom generic components like `ResizableIconButton` suppresses accessibility features for downstream icons.
**Action:** Always provide an optional `contentDescription: String? = null` parameter in low-level UI components and pass localized text (like "Sort ascending") at the usage sites to enhance screen reader support without breaking existing implementations.
