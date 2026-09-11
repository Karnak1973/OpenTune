
## 2024-05-15 - Dynamic Content Descriptions for Sort Headers
**Learning:** In reusable sort headers where the action icon changes based on state (e.g., sort ascending vs. descending), static content descriptions are insufficient. Users of screen readers need to know exactly what action the button will perform (its next state), not just its current state.
**Action:** When updating generic `IconButton`s to accept `contentDescription`, always ensure that stateful implementations pass dynamic string resources representing the action outcome (e.g., "Sort ascending" when clicking will change the sort to ascending).
