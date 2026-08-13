## 2024-06-03 - Accessible custom components
**Learning:** In OpenTune, custom interactive Jetpack Compose wrappers like `ResizableIconButton` should expose an optional `contentDescription: String? = null` parameter to pass to their underlying `Image`/`Icon` elements, avoiding hardcoded `null` values that break screen reader accessibility.
**Action:** When updating a reusable Jetpack Compose component to accept an optional `contentDescription` parameter defaulting to `null`, update at least one of its call sites (e.g., `SortHeader`) to pass a localized string resource.
