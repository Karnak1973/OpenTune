## 2025-02-20 - Adding Accessible Content Descriptions to Interactive Elements

**Learning:** In OpenTune, Jetpack Compose components like `ResizableIconButton` may lack a `contentDescription` parameter. When using them for interactive elements, ensure you modify the component to accept and pass a `contentDescription` to its underlying `Image` to maintain screen reader accessibility. Also, interactive sort elements require dynamic `contentDescription` mapping based on the ascending/descending state.
**Action:** Always verify if custom Compose wrappers pass `contentDescription` downwards. If not, add the parameter and default to null for backward compatibility, then pass it to child components. Use localized string resources for content descriptions.
