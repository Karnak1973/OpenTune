## 2024-07-24 - Exposing contentDescription in ResizableIconButton
**Learning:** Reusable UI components like `ResizableIconButton` with hardcoded `contentDescription = null` hide underlying context from screen readers across all implementations.
**Action:** Add an optional `contentDescription` parameter defaulting to null, and implement contextual strings at specific call sites like `SortHeader`.
