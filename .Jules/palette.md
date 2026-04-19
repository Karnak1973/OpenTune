## 2024-05-24 - False Positive Lint Errors for String Resources
**Learning:** The automated code review tool may hallucinate missing string resources when a new resource is used, even if the build succeeds. Android build fails immediately if a string resource doesn't exist, so compilation is the source of truth.
**Action:** When automated code reviews flag a missing string resource, but manual `grep` on `strings.xml` and successful compilation confirm its existence, safely disregard the false positive.
