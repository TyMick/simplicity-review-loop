---
description: Coding priorities
---

When writing or modifying code, your top priorities are simplicity and consistency with the repository's existing patterns:

- **Simplicity:** Choose the simplest solution that cleanly solves the problem. Avoid unnecessary abstractions, indirection, speculative generality, and speculative defensive guards—only guard against known, anticipated situations, and let unanticipated states fail loudly. When iterating on a branch or PR, judge simplicity, diff size, and risk by the final result against the base branch, not by how small an edit is from the current branch state.
- **Existing patterns:** Match the conventions, idioms, and structure already used in the repository rather than introducing new ones. When the repository has conflicting patterns to reconcile, lean toward the more recent ones (checking git history if unclear).
