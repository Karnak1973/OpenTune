## 2026-08-12 - [ResizableIconButton Accessibility]
**Learning:** Custom interactive Jetpack Compose wrappers often omit the contentDescription parameter for their underlying Image elements, breaking screen reader accessibility.
**Action:** Add an optional contentDescription parameter to wrapper components and pass localized string resources at their call sites.
