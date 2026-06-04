## 2024-06-04 - Fixed Missing "More Options" ARIA labels in History & Playlist Screens
**Learning:** Found an accessibility issue pattern where `contentDescription` is set to `null` for `R.drawable.more_vert` icons, denying screen readers context for "More options" menus.
**Action:** Used `stringResource(R.string.more_options_content_desc)` for all `R.drawable.more_vert` instances to improve screen reader accessibility in core components.
