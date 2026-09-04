## 2024-09-04 - [Accessibility] Added contentDescription to sort toggle icons

**Learning:** `ResizableIconButton` inside `SortHeader` was lacking `contentDescription` for accessibility, leaving screen readers silent about sort order actions (ascending vs descending).
**Action:** Always verify `ResizableIconButton` instances, especially icon-only buttons, have valid `contentDescription` mappings pointing to explicit `R.string.*` resources.
