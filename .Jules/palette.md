## 2024-05-24 - Accessibility in Custom Jetpack Compose Wrappers
**Learning:** Custom interactive Jetpack Compose wrappers (like ResizableIconButton) often hardcode contentDescription to null, silently breaking accessibility for screen readers across multiple call sites.
**Action:** Always expose an optional contentDescription parameter (defaulting to null) on Compose wrappers and propagate it to underlying Image/Icon elements, ensuring call sites provide localized strings for interactive elements.
