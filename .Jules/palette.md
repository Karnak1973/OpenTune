## 2026-08-10 - Added content descriptions for sort direction toggle
**Learning:** Interactive Jetpack Compose wrappers like ResizableIconButton should expose an optional contentDescription parameter to avoid hardcoded null values that break screen reader accessibility.
**Action:** Update custom Compose wrappers to accept and pass contentDescription to their underlying Image/Icon elements, and ensure dynamic icons provide matching dynamic string resources for accessibility.
