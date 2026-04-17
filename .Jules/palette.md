## 2024-04-17 - Added Content Description for More Options
**Learning:** `androidx.compose.material3.IconButton` uses its inner `Icon` for its screen reader announcement if `contentDescription` is provided on the `Icon` instead of the outer `IconButton`.
**Action:** Always verify `contentDescription` on the inner `Icon` when using `androidx.compose.material3.IconButton`, and use `stringResource(R.string.more_options_content_desc)` for vertical ellipses (`R.drawable.more_vert`).
