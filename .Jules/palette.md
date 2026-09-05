## 2024-05-24 - Content Descriptions for Dynamic Sort Toggles
**Learning:** When a UI component dynamically toggles between distinct states (e.g., ascending vs descending sort) represented by icon-only buttons, omitting dynamic content descriptions severely limits accessibility, as screen reader users cannot perceive the current toggle state.
**Action:** Always provide dynamically mapped `contentDescription` strings (e.g., `R.string.sort_descending` vs `R.string.sort_ascending`) to icon-only toggle buttons based on their current active state.
