## 2024-05-14 - Expose Accessibility in Reusable Components
**Learning:** Hardcoding `contentDescription = null` inside reusable Jetpack Compose components like `ResizableIconButton` forces all usages to be invisible to screen readers, causing widespread accessibility issues for custom buttons like the sort toggle in `SortHeader.kt`.
**Action:** Always expose an optional `contentDescription: String? = null` parameter on custom interactive Compose wrappers (placing it after `modifier`) and pass it down to the underlying `Image`/`Icon` element.
