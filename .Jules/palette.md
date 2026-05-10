## 2024-05-19 - Accessible Sort Direction Toggle
**Learning:** In OpenTune components, when a toggle icon button is used to switch between sorting ascending and descending, the `contentDescription` needs to dynamically reflect the current state (e.g., "Sort descending" or "Sort ascending") to accurately inform screen reader users. Hardcoding to `null` or a generic "Sort" fails to provide the necessary context.
**Action:** Always use a dynamic `stringResource` inside `contentDescription` for toggle buttons, selecting the appropriate string based on the current state variable.
