## 2024-07-14 - Use contentDescription for Icons
**Learning:** Some interaction elements in this code base (e.g., more_vert icons in Player.kt and Queue.kt) are using `contentDescription = null` which hurts accessibility since screen readers can't describe the icons.
**Action:** Replace `contentDescription = null` with `contentDescription = stringResource(R.string.more_options_content_desc)` for `R.drawable.more_vert` icons.
