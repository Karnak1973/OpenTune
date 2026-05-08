## 2024-05-18 - Dynamic Content Description for State-Toggling IconButtons
**Learning:** For Android Jetpack Compose interactive elements with dynamic states (like sort direction), `contentDescription` must be dynamically updated using conditional logic based on state rather than statically assigned or left null.
**Action:** Always provide state-dependent descriptive string resources for reusable toggle components, and ensure the core wrapper component accepts the `contentDescription` parameter.
