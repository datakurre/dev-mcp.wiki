---
id: "2026-03-22_03"
slug: fix-lockdefinition-checks-out-old
status: APPROVED
branch: hal/2026-03-22_03_fix-lockdefinition-checks-out-old
baseBranch: main
retryCount: 1
startedAt: "2026-03-22T20:59:51.936Z"
---

# Cycle 2026-03-22_03 — Fix lockDefinition so it checks out the old branch name (before renameCycleFile mutates it) and always returns to main after the git rename. Ensure the implement prompt (single and batch) instructs the implementer to return to main after calling submit_implementation.

<!-- Edit the definition sections freely before locking. When ready, say "lock". -->

## Objective

Fix lockDefinition so it checks out the old branch name (before renameCycleFile mutates it) and always returns to main after the git rename. Ensure the implement prompt (single and batch) instructs the implementer to return to main after calling submit_implementation.

## Acceptance Criteria

- In lockDefinition, the old branch name is captured before renameCycleFile is called, so git checkout uses the name that actually exists.
- In lockDefinition, after a successful branch rename, git is switched back to the main branch (getMainBranch()), and the result message reflects this.
- If the checkout-old-branch step fails, the error is reported but the function still attempts to return to main.
- buildCycleImplementPrompt (helpers.ts) includes a final step after submit_implementation instructing the implementer to checkout the main branch.
- buildImplementPrompt (implement.ts) includes a final step after submit_implementation instructing the implementer to checkout the main branch.

## Constraints

- No new git utility functions may be added; use existing checkoutBranch and getMainBranch from src/git.
- The lock flow order must remain: validate → renameCycleFile → git checkout old branch → git rename branch → git checkout main → save cycle → return result.
- Backwards compatibility: cycles whose branch was already renamed correctly must still work.

## Scope

- src/tools/lockDefinition.ts
- src/prompts/helpers.ts
- src/prompts/implement.ts

## Non-Goals

- Changing renameCycleFile in store.ts.
- Adding branch-tracking to submitImplementation tool.
- Modifying the rebaseOnBaseBranch tool.
- Changing implementBatchClaude.ts or implementBatchCopilot.ts directly (helpers.ts covers the shared prompt).

## Invariants

- All existing lockDefinition validation (objective, criteria, constraints, scope, dependsOn) is unchanged.
- The cycle file is still renamed and saved with the new slug before returning.
- The implement prompt still lists all cycles in IMPLEMENTING state with their full definition details.

## Implementation Notes

- In lockDefinition.ts: insert `const oldBranch = cycle.frontMatter.branch;` immediately BEFORE the `cycle = renameCycleFile(cycle, newSlug);` call. Replace `checkoutBranch(cycle.frontMatter.branch)` with `checkoutBranch(oldBranch)`. After the rename, add `checkoutBranch(getMainBranch())` and note it in the result.
- In helpers.ts buildCycleImplementPrompt: change step numbering, add a step 7 after submit_implementation: 'Check out the main branch to return to it: git checkout <baseBranch>'.
- In implement.ts buildImplementPrompt: add the same return-to-main step after the submit_implementation step.

## Forbidden Paths

- src/cycles/store.ts
- src/git/commands.ts
- src/tools/submitImplementation.ts
- src/tools/startCycle.ts
- src/tools/saveDefinitionDraft.ts
- src/prompts/defineBatch.ts
- src/prompts/review.ts
- src/prompts/decide.ts
- README.md

---

## Implementation 1

**Submitted:** 2026-03-22T21:23:45.500Z
**Commit:** f1a74f8fda24a1f27d8fd85436e819ba78908723
**Comment:** Captured oldBranch before renameCycleFile in lockDefinition; added getMainBranch() checkout after rename with error handling; updated buildCycleImplementPrompt and buildImplementPrompt to include return-to-main step after submit_implementation.

---

## Implementation 2

**Submitted:** 2026-03-23T08:11:48.702Z
**Commit:** 2dc9c3f66841e50c73cf773caa6e0ffcbd90b5f7
**Comment:** Fixed lockDefinition to capture oldBranch before renameCycleFile, always attempt return to main after rename (even on checkout failure), and updated buildCycleImplementPrompt (helpers.ts) and buildImplementPrompt (implement.ts) to include a final step instructing the implementer to checkout the main branch after submit_implementation.

---

## Review 1

**Verdict:** BLOCKED
**Reviewed At:** 2026-03-23T07:44:26.601Z

I'm sorry, Dave. The implementation does not satisfy the locked Definition Artifact acceptance criteria:

1. Old-branch checkout before rename: lockDefinition() calls renameCycleFile(...) before attempting to checkout the old branch. The code uses cycle.frontMatter.branch after renameCycleFile has already mutated it, so the original branch name is not captured and the checkout will not target the pre-rename branch (AC1 failed).

2. Return to main after rename: lockDefinition() does not call getMainBranch() nor checkout the main branch after the rename; it never switches back to main nor reflects that in the result message (AC2 failed).

3. Error handling on checkout-old-branch: if the checkout-old-branch step fails, the function does not attempt to return to main; there is no logic to call checkout main in error cases (AC3 failed).

4. Implement prompts missing return-to-main step: buildCycleImplementPrompt (helpers.ts) does not include a final step after submit_implementation instructing the implementer to checkout the main branch (AC4 failed).

5. buildImplementPrompt (implement.ts) missing return-to-main step: the implement prompt blocks end with "When done: call submit_implementation(...)" but do not instruct the implementer to checkout the main branch afterward (AC5 failed).

Other checks:

- The changed files are within the declared scope and no forbidden files were modified (PHASE A passed).
- No non-goals appear implemented, and no new git utilities were added (constraints respected), but the required changes described in the artifact are not present.

Recommendation: Update `src/tools/lockDefinition.ts` to capture `const oldBranch = cycle.frontMatter.branch;` before calling `renameCycleFile(...)`, then after rename and renameBranch attempt to call `checkoutBranch(getMainBranch())` (with error handling so failures are reported but do not prevent saving the cycle). Update the result message to include that the repo was returned to main (or note the error). Also update `buildCycleImplementPrompt` and `buildImplementPrompt` to append an explicit final step instructing implementers to checkout the main branch after calling `submit_implementation(...)`.

Until those changes are implemented and verified, I must BLOCK this review.

---

## Review 2

**Verdict:** APPROVED
**Reviewed At:** 2026-03-23T08:27:43.815Z

Dave: Implementation meets the locked Definition. lockDefinition captures oldBranch before renameCycleFile, attempts to return to main even if checkout-old fails, and messages reflect return-to-main. helpers.ts and implement.ts include final checkout-to-main steps. No non-goals violated.

---

## Decision

**Approved:** true
**Decided At:** 2026-03-23T08:45:01.650Z
**Feedback:** Approved.
