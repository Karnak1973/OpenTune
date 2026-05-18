## 2024-05-18 - Missing contentDescription for 'More options' icons
**Learning:** In the OpenTune codebase, the 'more_vert' icon is frequently used for opening context menus, but often lacks a proper contentDescription, which is bad for screen readers. Using stringResource(R.string.more_options_content_desc) is the appropriate fix.
**Action:** Update the 'contentDescription' of these Icon components to use the available string resource instead of null.
