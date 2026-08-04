
## 2024-08-04 - Expose Accessibility Labels in Reusable Compose Wrappers
**Learning:** Reusable custom Jetpack Compose UI wrappers like `ResizableIconButton` should not hardcode `contentDescription = null` for their underlying `Image`/`Icon` elements. This prevents consumers from supplying necessary accessibility labels, leading to missing screen reader support for interactive controls like sort direction toggles.
**Action:** When designing or refactoring reusable custom Compose wrappers, always expose an optional `contentDescription: String? = null` parameter that defaults to `null` but can be optionally populated by consumers.
