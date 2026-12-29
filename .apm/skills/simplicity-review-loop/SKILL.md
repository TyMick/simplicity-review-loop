---
name: simplicity-review-loop
description: Use when the user asks to run a simplicity or idiom review loop on uncommitted changes, a commit, or a branch diff.
---

Run an iterative review loop with a single reusable `simplicity-review` subagent until it returns `No findings.`.

1. **Start or reuse the subagent.** When continuing on the same change, reuse the existing reviewer. Otherwise start a `simplicity-review` subagent in a mode that supports follow-up messages. Keep its session open across rounds. Specify the exact diff to review (uncommitted changes, a commit, or `<base>..HEAD`) plus brief context on the goal and any accepted tradeoffs.
2. **Triage findings.** Verify each finding in the code before editing. Keep only concrete in-lane improvements (codebase idioms/testing patterns, simplification, removing speculative guards, or eliminating duplicated sources of truth)—only defend keeping a guard when it handles a known, anticipated situation rather than a hypothetical one. Reject out-of-lane bug/edge-case hunts or suggestions that add net complexity or defensive guards.
3. **Apply and follow up.** Apply clear in-lane improvements (ask the user first only if a finding involves a real tradeoff or broad scope change relative to the base branch, not just the current PR state) and run targeted checks as appropriate. When looping on uncommitted changes, keep changes uncommitted until the loop finishes; when looping on committed changes, commit after each round. Send the disposition of every finding (what changed and why anything was rejected) to the same subagent and ask it to re-review the new commit (or updated uncommitted diff).
4. **Finish cleanly.** Repeat until the subagent returns `No findings.` (if a disagreement persists after a rejection, stop and surface it to the user). For committed-change loops, once the loop ends, fold review-loop commits only into unpushed pre-review commits where they most make sense; squash any remaining review-loop commits together (for example, when all pre-review commits are already pushed).
