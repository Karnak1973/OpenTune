## 2024-05-18 - Missing Accessibility Labels on Icons
**Learning:** OpenTune components (such as TopPlaylistScreen, LocalPlaylistScreen, AlbumScreen, etc.) extensively use `Icon` composables with `contentDescription = null` for action buttons (Back, Select All, More Options, Search, Play, Shuffle). This limits usability for screen reader users.
**Action:** Extract repetitive null descriptions into dynamic accessibility labels using `stringResource` when possible, based on standard OpenTune UX guidelines (Back, Close, Select All, Deselect All, More Options, etc.).
