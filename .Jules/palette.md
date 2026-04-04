## 2026-04-04 - Missing Content Description in Icon-only App Bar Buttons
**Learning:** Interactive icon-only buttons (like back buttons) inside OpenTune's top app bars sometimes omit accessibility labels because the wrapper container (`IconButton`) doesn't inherently demand one, and the inner `Icon`'s `contentDescription` is incorrectly set to `null`.
**Action:** Always explicitly provide string resources (like `R.string.back`) to the `contentDescription` of the inner `Icon` inside custom `IconButton` wrappers to ensure screen readers can accurately announce navigation actions.
