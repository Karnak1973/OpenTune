## 2024-11-20 - Adding Accessibility Labels to Options Menus
**Learning:** Found multiple instances where the "More options" icon `painterResource(R.drawable.more_vert)` was missing a `contentDescription` because it was explicitly set to `null`. This prevents screen readers from properly announcing the action, making these components inaccessible.
**Action:** Replaced `contentDescription = null` with `contentDescription = stringResource(R.string.more_options)` on all `Icon` components displaying `R.drawable.more_vert` across the application's UI screens.
