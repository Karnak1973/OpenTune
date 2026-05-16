## 2026-05-16 - Dynamic Accessibility Labels for Toggle Buttons
**Learning:** When a toggle button (like a Like/Favorite button) changes state, its `contentDescription` should dynamically update to reflect the new state (e.g., "Remove like" instead of just "Like") for better screen reader accessibility, rather than using a static string or `null`.
**Action:** Use a condition to assign the appropriate string resource to the `contentDescription` parameter based on the button's toggle state variable.
