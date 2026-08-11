## 2024-05-18 - [Add optional contentDescription to custom Compose wrappers]
**Learning:** In OpenTune, custom interactive Jetpack Compose wrappers like `ResizableIconButton` often hardcode `contentDescription = null` for their underlying `Image`/`Icon` elements. This breaks screen reader accessibility when used for semantic actions like sort toggling.
**Action:** Expose an optional `contentDescription: String? = null` parameter (placed after `modifier`) on reusable components, and pass localized string resources from call sites.
