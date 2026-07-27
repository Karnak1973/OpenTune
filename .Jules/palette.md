
## 2024-05-24 - Surfacing Accessibility Properties
**Learning:** In Compose, creating custom interactive wrappers around standard elements (like `IconButton` around `Image`) often leads to hardcoding properties like `contentDescription = null` to simplify the component signature. This inadvertently strips accessibility context from all usages of that component.
**Action:** When designing or refactoring reusable UI wrappers, always explicitly expose accessibility properties (like `contentDescription` as an optional parameter) and pass them down to the underlying elements.
