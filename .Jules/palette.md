## 2025-06-25 - Add Accessibility Label for More Options
**Learning:** Added `more_options_content_desc` to screen reader description for `R.drawable.more_vert` (more options button) which was previously null.
**Action:** Always check action icons (like more options, back, search) for null content descriptions and assign proper localized strings.
