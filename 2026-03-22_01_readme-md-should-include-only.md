---
id: "2026-03-22_01"
slug: readme-md-should-include-only
status: APPROVED
branch: hal/2026-03-22_01_readme-md-should-include-only
baseBranch: main
retryCount: 0
startedAt: "2026-03-22T20:46:41.223Z"
---

# Cycle 2026-03-22_01 — README.md should include only clear instructions for end-users on how to configure this MCP (npx run git+https://github.com/datakurre/dev-mcp.git) and how to prompt it through one or more cycles.

<!-- Edit the definition sections freely before locking. When ready, say "lock". -->

## Objective

README.md should include only clear instructions for end-users on how to configure this MCP (npx run git+https://github.com/datakurre/dev-mcp.git) and how to prompt it through one or more cycles.

## Acceptance Criteria

- README.md contains a configuration section showing exactly `npx run git+https://github.com/datakurre/dev-mcp.git` as the install/run command.
- README.md contains a usage section explaining how to paste objectives (one per paragraph, blank line between each) to start cycles.
- README.md explains how to lock a draft definition using `lock <cycle-id>` or `lock`.
- README.md does not contain developer-oriented content such as build commands, watch mode, Claude Code MCP config JSON, or stage-by-stage workflow internals.
- All instructions are written from the perspective of an end-user who has never seen the source code.

## Constraints

- Only README.md may be modified.
- The npx command must be reproduced verbatim: `npx run git+https://github.com/datakurre/dev-mcp.git`.
- No new files may be created.

## Scope

- README.md

## Non-Goals

- Documenting the internal Define→Implement→Review→Decide pipeline for developers.
- Documenting VSCode mcp.json or Claude Code MCP configuration.
- Documenting build or watch commands.
- Updating any source files other than README.md.

## Invariants

- All other files in the repository remain unchanged.
- The git history on main is not altered.

## Implementation Notes

- Replace the entire content of README.md; do not attempt a partial patch.

## Forbidden Paths

- src/index.ts
- src/tools.ts
- src/prompts.ts
- package.json
- Makefile
- tsconfig.json

---

## Implementation 1

**Submitted:** 2026-03-23T08:07:46.472Z
**Commit:** 73f428619eb0a1e19d284904473ab10f8c26e0e2
**Comment:** Replaced entire README.md with end-user-only content: configuration section with verbatim npx command, usage section explaining one objective per paragraph with blank line separating multiple objectives, and locking instructions covering both 'lock' and 'lock <cycle-id>'. Removed all developer-oriented content (build commands, watch mode, VSCode/Claude MCP config JSON, and internal pipeline details).


---

## Review 1

**Verdict:** APPROVED
**Reviewed At:** 2026-03-23T10:27:03.416Z

README.md meets the locked definition: contains the exact npx command, clear usage instructions (one objective per paragraph), and lock instructions. No developer-only build/watch/Claude config content detected. Only README.md was modified in this cycle. Approving.


---

## Decision

**Approved:** true
**Decided At:** 2026-03-23T11:02:44.934Z
**Feedback:** Approved.
