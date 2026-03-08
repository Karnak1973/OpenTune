## 2024-03-08 - Accessibility labels on dynamic icons
**Learning:** When using AnimatedVisibility to show icons that represent dynamic states (e.g. play/replay), the contentDescription must match exactly the states of the icon to prevent screen readers from reading incorrect actions. Also, new strings.xml values might need to be created if not present.
**Action:** When adding contentDescription to an Icon wrapped in an AnimatedVisibility or state-dependent block, make sure to evaluate all branches of the state and provide the matching string resources.
