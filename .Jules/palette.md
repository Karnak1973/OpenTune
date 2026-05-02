## $(date +%Y-%m-%d) - Dynamic Accessibility Labeling for Sort Direction

**Learning:** Sort direction toggles (like arrows in a `SortHeader`) often visually communicate state (up vs. down) but leave screen readers with a generic or null label if the action isn't described. Simply putting a `contentDescription` on the inner `Image` wrapped by `.clickable` announces the description correctly, but it must be updated dynamically when the sort state changes to reflect the *new* state or the *current* state accurately to the user.
**Action:** Always provide a dynamic `contentDescription` parameter to custom interactive image/icon wrappers like `ResizableIconButton`, and pass a specific `stringResource` representing the current visual state.
