
## 2024-05-18 - Missing content description for Sort toggle
**Learning:** Reusable interactive icon wrappers in Compose (like ResizableIconButton) were hardcoding `contentDescription = null` for their internal Images, completely breaking screen reader accessibility for any button using them (e.g., the sort direction toggle in SortHeader).
**Action:** Always expose an optional `contentDescription: String? = null` parameter on custom Compose wrappers, pass it through to the underlying Icon/Image, and actively provide dynamic localized strings mapping to state (e.g., sort_descending/ascending) at the call sites.
