## 2024-05-18 - ResizableIconButton contentDescription
**Learning:** Hardcoded `null` for `contentDescription` in custom wrappers like `ResizableIconButton` prevents caller components like `SortHeader` from passing dynamic accessibility labels, degrading screen reader support.
**Action:** Always expose an optional `contentDescription: String? = null` in custom Compose wrappers and update call sites to use descriptive string resources.
