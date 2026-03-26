

## 2024-10-24 - Icon Buttons Accessibility
**Learning**: Missing accessibility strings on common action items like sorting and favoriting makes the app difficult for screen reader users. Reusable components like `ResizableIconButton` should always expose `contentDescription` as an optional parameter, and this parameter should be applied as `onClickLabel` on the `.clickable()` modifier to avoid double announcements if `Image`'s `contentDescription` is also set.
**Action**: Modified `ResizableIconButton` to accept `contentDescription` and apply it to `.clickable()`. Also updated components that use these icon buttons (e.g., `SortHeader` and `SongMenu`) to pass dynamic string resources based on the current UI state.
