## UX/a11y insights journal

## 2024-05-15 - [A11y] Missing contentDescription on ResizableIconButton
**Learning:** The custom `ResizableIconButton` wrapper component swallows the `contentDescription` property because it statically sets it to `null` for the underlying `Image`. This creates a systemic accessibility issue for all icon-only buttons using this component, causing screen readers to be silent.
**Action:** Always check custom wrapper components for accessibility properties and expose them as optional parameters. When adding `contentDescription` to a wrapper, make sure to update call-sites that should have labels (e.g., `SortHeader`) with descriptive string resources to ensure the accessibility improvement is complete.
