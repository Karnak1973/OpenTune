## 2024-07-24 - Add contentDescription to Jetpack Compose wrappers
**Learning:** In OpenTune, custom interactive Jetpack Compose wrappers like `ResizableIconButton` should expose an optional `contentDescription: String? = null` parameter to pass to their underlying `Image`/`Icon` elements, avoiding hardcoded `null` values that break screen reader accessibility.
**Action:** Always verify if custom Compose UI components support passing `contentDescription` and update them and their call sites if they hardcode it to `null`.
