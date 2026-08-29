## 2026-08-29 - Accessible Sort Toggles
**Learning:** Reusable icon button components often default their underlying image content descriptions to null, resulting in unlabelled interactable elements when used in specialized contexts like sort headers.
**Action:** When adding accessible content descriptions to dynamic controls, expose an optional parameter defaulting to null in the shared component, allowing specific call sites to supply context-aware localized strings based on state (e.g., sort ascending vs. descending).
