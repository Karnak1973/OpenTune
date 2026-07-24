## 2024-07-24 - Screen reader dynamic sort icons
**Learning:** Reusable jetpack compose wrappers for Image/Icon often hardcode `contentDescription = null`, which breaks accessibility when they are used as buttons (like sort descending/ascending arrows).
**Action:** Always expose an optional `contentDescription: String? = null` parameter in UI wrappers and pass it to underlying components to allow context-specific accessibility labels.
