
## 2024-05-18 - OpenTune ResizableIconButton Accessibility
**Learning:** Found a common pattern in custom generic interactive composables (like `ResizableIconButton`) where `contentDescription` is hardcoded to `null` on the inner `Image`/`Icon` element. This creates a widespread accessibility gap because it prevents setting meaningful screen reader labels when these reusable components are instantiated (e.g. for sort toggle buttons).
**Action:** Always expose a `contentDescription: String?` parameter in generic interactive UI components and pass it down, and provide descriptive string resources for dynamic state changes like sorting directions.
