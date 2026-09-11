
## 2025-02-18 - Missing contentDescription plumbing in shared Compose components
**Learning:** Custom UI wrappers around foundational Compose elements (like `ResizableIconButton` wrapping `Image`) often hardcode `contentDescription = null` to simplify their API, preventing call sites from providing accessible labels for dynamic icons (e.g., sort toggles).
**Action:** When updating call sites for accessibility, trace the component hierarchy to ensure the target component exposes and correctly forwards a `contentDescription` parameter to the underlying native element.
