## 2024-05-20 - Accessible Sort Toggles
**Learning:** Reusable icon buttons often default to `contentDescription = null` to avoid clutter, but this breaks accessibility when used for meaningful actions like sort toggles.
**Action:** When using icon-only buttons for actions, ensure the underlying component accepts a `contentDescription` parameter and pass localized string resources that reflect the current state (e.g., "Sort descending" vs "Sort ascending").
