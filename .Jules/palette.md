## 2024-05-18 - Missing contentDescription on custom Icon wrapper
**Learning:** Custom interactive wrappers like `ResizableIconButton` in OpenTune hardcode `contentDescription = null` for the inner `Image`, masking the core action from screen readers even when the button acts as a toggle.
**Action:** When auditing custom Compose components, explicitly verify that `contentDescription` is passed down as a parameter from the wrapper to the inner visual element.
