## 2024-05-24 - Custom IconButton Accessibility Block
**Learning:** The app's core `ResizableIconButton` component hardcoded `contentDescription = null`, preventing any instance from being accessible even if the developer wanted to provide a description. This is a common pattern where wrapper components swallow accessibility props.
**Action:** Always expose `contentDescription` parameters in custom Icon/Image wrapper components to ensure screen readers can announce them.
