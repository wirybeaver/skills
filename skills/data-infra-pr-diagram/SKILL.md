---
name: data-infra-pr-diagram
description: Explain a data infrastructure change with an ASCII data-flow diagram for a single PR or a stack of PRs.
---

Trace one small, concrete example from input to observable outcome. Inspect the PR diff and the relevant code or plans to verify what each PR changes.

1. Choose an input that exercises the change. Give reviewers enough context to understand the starting layout, the execution path, and the problem the PR addresses.
2. Draw a fenced `text` diagram in execution order. Show the key data structures and concrete field values at each relevant step. Label arrows with the operation that reads, passes, or transforms those values. When metadata changes, show how the plan and its actual inputs reflect the change.
3. For a PR stack, place each PR number or established roadmap label beside the structure or operation it introduces. Show how each PR's output feeds the next one.
4. Add a short explanation that ties the traced change to its benefit. Label illustrative values and distinguish expected effects from measured results.

Before delivering, follow the same example value through every step. For a bucketed join, this could be `source bucket 21 -> aligned group ID 5 -> stage partition index 6 -> task-local index 0`. Name each value by what it represents so reviewers can tell when an identity stays fixed and an index changes.
