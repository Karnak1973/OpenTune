## 2024-05-24 - Content Descriptions for Reusable Icon Buttons
**Learning:** Reusable components like `ResizableIconButton` that wrap an `Image` or `Icon` often hardcode `contentDescription = null` initially. When they are reused for interactive UI elements (like sort toggles), they need a way to receive meaningful screen reader descriptions.
**Action:** Expose a `contentDescription: String? = null` parameter in the reusable component and map it to the underlying visual element so consuming components can pass dynamic strings (e.g., sort ascending vs descending).
