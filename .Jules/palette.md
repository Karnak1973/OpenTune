## 2026-08-03 - [Accessible Custom Components]
**Learning:** In Jetpack Compose apps, custom wrapper components for images or icons (like `ResizableIconButton`) often hardcode `contentDescription = null`, effectively blocking developers from adding accessibility labels at the call site. Screen reader users need dynamic states like sort direction explicitly described.
**Action:** When auditing or creating custom icon wrappers, always ensure they expose an optional `contentDescription: String? = null` parameter that passes through to the underlying `Image` or `Icon` element.
