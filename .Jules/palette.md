## 2025-05-15 - Dynamic Content Descriptions for State-dependent Icons
**Learning:** When a Jetpack Compose `Icon` uses a conditional `painterResource` (e.g., switching between 'Back' and 'Search' icons based on state), the `contentDescription` must mirror this exact dynamic condition to provide accurate screen reader context, rather than using a static label or leaving it `null`.
**Action:** Always verify that `contentDescription` logic matches `painterResource` logic in interactive UI components.
