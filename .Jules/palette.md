## 2024-05-24 - Accessibility Content Descriptions for Icon-Only Sort Buttons
**Learning:** Interactive icon-only buttons (like the sort order toggler) that lack content descriptions are inaccessible to screen readers, leaving users unaware of the button's purpose or current state (e.g., ascending vs. descending).
**Action:** Update the component parameters to accept an optional `contentDescription` parameter and pass it to the underlying `Image`. Then, conditionally provide descriptive resource strings based on the toggle state.
