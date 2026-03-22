## 2025-03-22 - HideOnScrollFAB Accessibility
**Learning:** Adding accessibility parameters to reusable components like `HideOnScrollFAB` requires ensuring all usages provide descriptive strings instead of defaulting to `null`, ensuring screen reader support.
**Action:** When creating wrapper UI components for icons and buttons, always accept an explicit `contentDescription: String?` parameter instead of swallowing accessibility props.
