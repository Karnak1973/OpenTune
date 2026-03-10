## 2026-03-10 - Custom Compose Wrappers Hiding Accessibility
**Learning:** Custom Compose wrapper components for `Icon` and `Image` can swallow accessibility properties (like `contentDescription`) if they don't explicitly declare and pass them down. This means an entire class of UI elements can silently become invisible to screen readers across an application.
**Action:** Always check custom UI wrappers (like `ResizableIconButton`) to ensure they expose a `contentDescription` parameter and that their call-sites are actively using it.
