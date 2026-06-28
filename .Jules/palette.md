## 2024-05-19 - Added accessibility description to Sort toggle icons
**Learning:** In Android/Compose applications, interactive toggle icons (like sort ascending/descending) should have dynamic `contentDescription` properties reflecting their current state for screen readers, instead of hardcoding to `null`.
**Action:** Always check interactive components for missing or static content descriptions, especially for sorting toggles or actionable state changes.
