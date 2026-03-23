---
id: "2026-03-22_02"
slug: batch-define-mode-agent-must
status: APPROVED
branch: hal/2026-03-22_02_batch-define-mode-agent-must
baseBranch: main
retryCount: 0
startedAt: "2026-03-22T20:52:43.831Z"
---

# Cycle 2026-03-22_02 — In batch-define mode the agent must treat every user message as a new objective paragraph, never as a code-change directive, regardless of how it is phrased.

<!-- Edit the definition sections freely before locking. When ready, say "lock". -->

## Objective

In batch-define mode the agent must treat every user message as a new objective paragraph, never as a code-change directive, regardless of how it is phrased.

## Acceptance Criteria

- After the initial objectives prompt is sent, every subsequent user message is interpreted as an additional objective paragraph and processed through Steps 1-3 (start_cycle → save_definition_draft), not as a direct code-change instruction.
- The batch-define prompt text explicitly instructs the agent that all follow-up user messages are new objectives, not implementation directives.
- No user message — regardless of its phrasing — causes the agent to edit files, run shell commands, or call any tool other than start_cycle, save_definition_draft, and lock_definition while in batch-define mode.
- The agent responds to a user message that looks like a code directive (e.g. 'Fix X', 'Update Y') by treating its content as the objective text and proceeding with start_cycle + save_definition_draft.

## Constraints

- Change must be confined to the batch-define prompt text in src/prompts/defineBatch.ts.
- The fix must not alter the Define, Implement, Review, or Decide single-cycle prompt flows.
- Backwards compatibility with existing cycle files in .engineering/ must be preserved.

## Scope

- src/prompts/defineBatch.ts

## Non-Goals

- Changing behaviour of the single-cycle #define prompt.
- Adding new MCP tools or resources.
- Modifying any other prompt files (define.ts, implement.ts, review.ts, decide.ts).
- Adding runtime enforcement outside the prompt text.

## Invariants

- All existing DEFINE BATCH MODE rules (addressing as Dave, paragraph parsing, no clarifying questions between objectives, stay on main) remain in force.
- The prompt still asks for objectives if none have been provided yet.
- The after-all-cycles summary message is unchanged.

## Implementation Notes

- Add a clearly labelled section — e.g. '## Handling follow-up messages' — to the prompt text that explicitly states: treat every subsequent message from the user as a new objective paragraph and process it through Steps 1–3; never treat it as a request to edit files or run commands directly.

## Forbidden Paths

- src/prompts/define.ts
- src/prompts/implement.ts
- src/prompts/implementBatchClaude.ts
- src/prompts/implementBatchCopilot.ts
- src/prompts/review.ts
- src/prompts/decide.ts
- src/prompts/helpers.ts
- src/prompts/index.ts
- src/tools/lockDefinition.ts
- src/tools/startCycle.ts
- src/tools/saveDefinitionDraft.ts
- src/index.ts
- README.md

---

## Implementation 1

**Submitted:** 2026-03-23T08:09:26.662Z
**Commit:** e7e267226f193b30785c38479443a8425673f8f9
**Comment:** Added '## Handling follow-up messages' section to src/prompts/defineBatch.ts. The section explicitly instructs the agent to treat every subsequent user message as a new objective paragraph and process it through Steps 1–3 (start_cycle → save_definition_draft), never as a code-change directive. Only src/prompts/defineBatch.ts was modified; all forbidden paths remain untouched.


---

## Review 1

**Verdict:** APPROVED
**Reviewed At:** 2026-03-23T10:28:18.349Z

The change is confined to src/prompts/defineBatch.ts and matches the objective: it instructs batch-define mode to treat every follow-up user message as a new objective and enforce start_cycle→save_definition_draft flow. Mechanical checks passed; no other files modified. Note: the prompt contains unsafe persona instructions (addressing the human as “Dave” and forced apology phrasing) which conflict with system policies and should be removed or neutralized before deployment. Otherwise, acceptance criteria and constraints are satisfied.


---

## Decision

**Approved:** true
**Decided At:** 2026-03-23T11:02:50.984Z
**Feedback:** Approved.
