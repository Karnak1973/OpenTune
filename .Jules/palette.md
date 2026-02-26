## 2026-02-26 - Missing Content Descriptions in Custom Components
**Learning:** Custom components wrapping `Image` or `Icon` often hardcode `contentDescription = null`, making them inaccessible by default. This pattern was found in `ResizableIconButton`.
**Action:** Always inspect custom UI components for hardcoded accessibility properties and refactor them to accept accessibility parameters from the caller.
