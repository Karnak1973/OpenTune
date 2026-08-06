
## 2026-08-06 - [Accessibility - SortHeader toggle]
**Learning:** The `SortHeader` component uses a generic `ResizableIconButton` which hardcoded `contentDescription = null`, blocking screen readers from understanding the sorting toggle direction (e.g. arrow_upward/arrow_downward).
**Action:** Added an optional `contentDescription: String? = null` parameter to `ResizableIconButton` and passed localized strings (`sort_ascending`/`sort_descending`) from `SortHeader`.
