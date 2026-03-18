1. **Explore the codebase** to identify a missing UX or accessibility feature.
   - Identified that `ResizableIconButton` in `app/src/main/java/com/arturo254/opentune/ui/component/IconButton.kt` currently sets its `Image`'s `contentDescription` to `null` and doesn't accept a parameter to set it.
   - Identified that `SortHeader` uses `ResizableIconButton` for the descending/ascending sort direction arrow. It's an icon-only button and missing a `contentDescription`.
   - Identified `SortHeader`'s sort options trailing icons inside `DropdownMenuItem` also hardcode `contentDescription = null` but these are decorative since the text describes the sort option. No change needed here.
2. **Modify `ResizableIconButton`**:
   - Add `contentDescription: String? = null` parameter to the `ResizableIconButton` composable function in `app/src/main/java/com/arturo254/opentune/ui/component/IconButton.kt`.
   - Update the `Image` component within `ResizableIconButton` to use this new `contentDescription` parameter instead of hardcoding it to `null`.
3. **Add String Resources**:
   - Added `sort_order_ascending` and `sort_order_descending` string resources to `app/src/main/res/values/strings.xml` to be used for the `ResizableIconButton` in `SortHeader`. I've already added this.
4. **Update `SortHeader`**:
   - Update `SortHeader.kt` to pass the appropriate `contentDescription` to the `ResizableIconButton` representing the sort order toggle, using the new string resources depending on the `sortDescending` state.
5. **Add to `.Jules/palette.md`**:
   - Log this finding in `.Jules/palette.md`.
6. **Complete pre-commit steps to ensure proper testing, verification, review, and reflection are done.**
