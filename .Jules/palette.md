## 2026-05-12 - Dynamic contentDescription for state toggles
**Learning:** When a UI component acts as a toggle between two states (e.g., sorting ascending vs. descending) and uses different icons to represent these states, hardcoding `contentDescription = null` or a static string makes the current state invisible to screen readers.
**Action:** Expose a `contentDescription` parameter on custom interactive components (like `ResizableIconButton`) and pass a dynamically resolved `stringResource` that accurately reflects the current state variable.
