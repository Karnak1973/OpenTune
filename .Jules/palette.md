## 2025-02-14 - Interactive Icons without Accessibility Labels
**Learning:** In TopAppBar and Search bar components, navigation and clear icons often lack dynamic `contentDescription`s when switching states (e.g., search to back arrow). This pattern makes these core interactive elements invisible to screen readers, severely impacting accessibility.
**Action:** Extract dynamic icon selection conditions into a local variable and use it to conditionally set both `painterResource` and `contentDescription` with appropriate `stringResource`s.
