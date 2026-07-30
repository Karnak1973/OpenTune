## 2024-07-30 - Custom UI Component Accessibility
**Learning:** Custom Jetpack Compose components like ResizableIconButton frequently default to null content descriptions, preventing screen readers from accessing vital dynamic UI state like sort direction toggles.
**Action:** Always add an optional contentDescription parameter to custom Compose icon wrappers and supply context-aware string resources based on component state.
