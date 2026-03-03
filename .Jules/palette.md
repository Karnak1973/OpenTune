## 2025-03-03 - Added missing content description to sort button
**Learning:** Reusable components like `ResizableIconButton` may lack accessibility support (e.g. `contentDescription`) by default, leading to downstream usages (like `SortHeader`) silently failing to provide context to screen readers.
**Action:** When working with reusable Jetpack Compose components, always ensure parameters for accessibility attributes are exposed and properly propagated to the underlying interactive elements.
