## 2025-02-20 - Add accessibility string resource to More Options icons
**Learning:** Hardcoded `null` for `contentDescription` on interactive "More options" icons reduces screen reader discoverability in OpenTune's library components.
**Action:** Expose an explicit localized string `R.string.more_options` when declaring interactive icons with generic iconography.
