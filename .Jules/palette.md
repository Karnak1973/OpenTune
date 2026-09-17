## 2024-10-27 - MainActivity SearchBar Accessibility
**Learning:** Found that `contentDescription` on interactive TopAppBar elements like `Icon`s in search fields were set to `null` in `MainActivity.kt`.
**Action:** Always verify that interactive visual elements, especially leading and trailing icons in search or navigation bars, have explicitly defined string resources mapped to their content descriptions rather than passing `null`.
