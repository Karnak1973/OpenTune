
## 2024-05-18 - Accessibility label for dynamic TopAppBar navigation icon
**Learning:** When a Jetpack Compose `Icon` dynamically switches its `painterResource` based on a condition (e.g., toggling between a back arrow and a search icon in a `TopAppBar`), it's crucial to extract that condition into a local variable. This allows the `contentDescription` to accurately resolve the matching accessibility string resource without duplicating complex evaluation logic, ensuring screen readers stay synchronized with the visual state.
**Action:** Extract dynamic condition logic for interactive icons into a local variable before passing it to both `painterResource` and `contentDescription` attributes in Compose UI components.
