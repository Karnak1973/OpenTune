## 2026-05-25 - Sort Header Accessibility
**Learning:** ResizableIconButton wrappers often have null content descriptions inside, and for sorting toggles specifically, the screen reader needs to know the direction of the sort (ascending vs descending).
**Action:** When a toggle icon button is used to switch between states (e.g., sorting ascending and descending), dynamically update the `contentDescription` string resource based on the state variable to accurately reflect the current toggle state for screen readers, instead of hardcoding to `null` or a static string.
