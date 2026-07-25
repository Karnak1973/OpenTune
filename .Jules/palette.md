## 2024-07-25 - Custom Compose Component Accessibility
**Learning:** In Android Jetpack Compose apps, custom interactive wrappers like `ResizableIconButton` often hardcode `contentDescription = null` for their underlying `Image`/`Icon` elements, breaking screen reader accessibility.
**Action:** Expose an optional `contentDescription: String? = null` parameter in the wrapper signature and pass it to the underlying element, allowing call sites (like `SortHeader`) to provide localized string resources mapping to state changes.
