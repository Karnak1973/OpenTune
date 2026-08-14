## 2026-08-14 - Accessible Empty Placeholders
**Learning:** Custom UI components like `EmptyPlaceholder` that wrap `Image` or `Icon` elements should not hardcode `contentDescription = null`. This breaks screen reader accessibility when the graphic provides context (like a search icon indicating no results found). They must expose an optional `contentDescription` parameter.
**Action:** Add `contentDescription: String? = null` to custom wrappers and pass localized strings at call sites where the graphic provides context.
