## 2025-02-18 - Hardcoded Content Description Null
**Learning:** Found a reusable component `ResizableIconButton` that hardcoded `contentDescription = null` for its internal `Image`. This silences accessibility for all usages, even when the button is interactive.
**Action:** When auditing custom button components, always check if they expose `contentDescription` or force it to null. Ensure foundational components support accessibility attributes.
