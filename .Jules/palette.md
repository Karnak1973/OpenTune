## 2024-05-18 - Replacing Empty String `contentDescription` in FilterChips
**Learning:** Found several instances in the library screens where `contentDescription = ""` was being used for the 'Close' icon inside interactive `FilterChip` components. This is bad for accessibility because screen readers will skip the actionable element if its description is completely empty.
**Action:** Replaced `""` with `stringResource(R.string.close)` in `LibraryAlbumsScreen.kt`, `LibrarySongsScreen.kt`, and `LibraryArtistsScreen.kt` to ensure proper screen reader support for the deselect action.
