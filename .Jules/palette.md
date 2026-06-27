## 2024-05-14 - Accessibility improvements in Search Bar
**Learning:** Found several search and clear text icons in the main top app bar that were missing their `contentDescription` properties. Screen reader users would have a difficult time navigating without knowing what those buttons do.
**Action:** Replace `contentDescription = null` with dynamic descriptions using string resources that respond to the button's context (e.g. `R.string.search` vs `R.string.back`). And for the clear text icon use `R.string.clear`.
