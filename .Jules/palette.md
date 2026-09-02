## 2024-05-24 - Accessibility improvements for Compose icons
**Learning:** In Compose components like `ReleaseNotesCard`, icons are often left with `contentDescription = null`, which hides their context from screen readers, especially when they represent important states (like errors or information).
**Action:** When creating or reviewing UI components, always ensure that purely decorative icons are appropriately differentiated from informative icons. For informative icons, provide localized string resources as `contentDescription` to improve accessibility.
