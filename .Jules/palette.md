
## 2024-05-24 - Exposed contentDescription on ResizableIconButton
**Learning:** Custom interactive wrappers like ResizableIconButton in OpenTune default their internal Icon/Image to null contentDescriptions, breaking accessibility if not explicitly passed down.
**Action:** Always ensure custom wrapper components expose an optional contentDescription parameter (placed after modifier) and pass it to their underlying image, then supply localized string resources at their call sites.
