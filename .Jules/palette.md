## 2026-02-28 - Added optional contentDescription to ResizableIconButton
**Learning:** Found that custom reusable icon button `ResizableIconButton` hardcoded `contentDescription = null`.
**Action:** Always add an optional `contentDescription` parameter to reusable components so they can be accessible by screen readers.

## 2026-02-28 - Implement accessibility for SortHeader sort toggle
**Learning:** Users who use screen readers did not have context about the state of the sort toggle (ascending/descending).
**Action:** Used string resources to conditionally announce the current state of the sort toggle when interacting with the sort button.
