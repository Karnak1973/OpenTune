## 2024-05-18 - Component Wrappers Hiding Accessibility
**Learning:** Reusable Compose wrapper components for Images/Icons (like `ResizableIconButton`) often swallow accessibility properties if they don't explicitly expose a `contentDescription` parameter. This results in inaccessible icon-only buttons.
**Action:** Always ensure custom Image/Icon wrappers expose a `contentDescription` parameter (defaulting to `null` if appropriate) so callers can provide meaningful string resources for screen readers.
