## 2026-08-20 - [Add content descriptions to sort toggles]
**Learning:** Reusable components like `ResizableIconButton` that wrap icons often default their `contentDescription` to null. To enable screen readers without breaking the component's generic nature, we must expose `contentDescription` as an optional parameter and pass localized `R.string` values from call sites like `SortHeader`.
**Action:** Always check reusable icon wrappers for hardcoded null descriptions and thread optional parameters through to call sites.
