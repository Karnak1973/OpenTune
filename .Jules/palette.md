## 2024-05-14 - Expose Accessibility Labels in Custom Compose Wrappers
**Learning:** Custom Compose icon wrappers (like `ResizableIconButton`) that hardcode `contentDescription = null` hide crucial interactive elements from screen readers, even if developers want to provide a label at the call site (e.g., in `SortHeader`).
**Action:** Always expose a `contentDescription: String? = null` parameter on reusable Compose components that wrap `Icon` or `Image`, passing it through to the inner component so call sites can supply appropriate accessibility announcements.
