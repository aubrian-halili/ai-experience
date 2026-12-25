---
name: feature
description: >-
  Implement an approved plan (e.g., "implement the plan", "build the feature", "start working on it")
  through test-driven milestones, then gate completion with /gate (READY) before handing off to the user for /commit and /pr.
  Requires an approved plan in .planning/STATE.md containing a Jira ticket ID; branches off main automatically if needed.
  Not for: planning (use /plan); not for: creating tickets (use /jira).
allowed-tools: Read, Grep, Glob, Write, Edit, Agent, Skill, Bash(npm *, npx *, node *, git *, make *, acli *)
disable-model-invocation: true
---

**Current branch:** !`git branch --show-current`

## Process

### 1. Pre-flight

**Gate 1 — Plan required:**
Check if `.planning/STATE.md` exists.
- If not found → stop and instruct the user to run `/plan` then `/jira` before re-running.
- If found → load it.

**Gate 2 — Jira ticket ID in STATE.md:**
Extract the Jira ticket ID(s) from the Tickets section of `.planning/STATE.md`. If there are several, ask which one this run targets (it names the branch).
- If no ticket ID is found → stop and instruct the user to run `/jira` to record one, then re-run.

**Gate 3 — Branch check:**
If on `main` or `master`, create and switch to the branch listed for that ticket in the **Branch Name** column of the Tickets table (if that column is missing, use `<TICKET_ID>-<kebab-summary>` per git conventions). Do not ask for approval; report the branch name.

**Fetch requirements:**
- Fetch ticket details: `acli jira workitem view <TICKET_ID>` — read scope, requirements, and acceptance criteria.
- Cross-reference the plan's Definition of Done and phases with the ticket's acceptance criteria. If scope diverges, pause for user resolution.
- If `acli` fails, apply `.claude/rules/tool-reliability.md`. Here the "proceed anyway" option means implementing against the plan's Definition of Done only. The hand-off must then say that the ticket's acceptance criteria were not cross-checked.

### 2. Design

- Break down each plan phase into incremental milestones using `@references/templates.md`.
- **Preserve the plan's vertical slicing.** Each milestone should keep its phase shippable end-to-end (schema → logic → interface for that slice); do not split a phase into a horizontal layer that leaves it half-wired until a later milestone.

### 3. Implement

- Record the milestones in `.planning/STATE.md` under a `### Milestones` heading in the **State** section (the Plan section is immutable), grouped by phase, in the format from `@references/templates.md`. Update the State Progress table as each phase moves through `In Progress` → `Complete`. STATE.md is the tracker; do not rely on a task-tracking tool, which may not exist in the session.

**Default scope — all phases.** Implement *every* phase of the plan before moving on to §4, without pausing for approval between phases. Only narrow this when the user asks — e.g. "just phase 1", "stop after the API slice", or a resumed run that explicitly targets one phase.

For each milestone:
- **Independent milestones** — dispatch an `implementation-worker` agent with the fields its task contract expects: Goal, Files to modify, Files to create, Acceptance criteria, Context.
  - Worker brief must specify: remove orphaned imports/vars caused by the change, but leave pre-existing dead code alone; and apply the comment discipline below.
  - The worker's worktree starts from the last commit and cannot see uncommitted work from earlier milestones. Dispatch one only for a milestone that touches no file changed earlier in this run; implement the others inline.
  - The worker does not commit. When it returns, copy its changes onto the feature branch: `git -C <worktree> add -A && git -C <worktree> diff --cached --binary | git apply`. If the patch does not apply, or the worker reports any criterion as FAIL, finish the milestone inline before checking it off.
- **Sequential milestones** — implement inline, in order.

**Comment discipline.** Do not narrate the change (`// added for UN-1234`, `// new logic`) or label self-evident structure (`// imports`, `// constructor`, banner separators). Remove redundant or now-stale comments only on lines the milestone already changes — leave unrelated pre-existing comments alone, same as pre-existing dead code.

**Optional checkpoint commits.** Only if the user has asked for per-phase commits: after a phase's milestones pass their own verification, commit that phase on the feature branch (message per git conventions) so phases stay independently revertable and survive a context reset. Otherwise do not commit here — the default hand-off to `/commit` in §5 stands (per governance, commit only when the user asks).

### 4. Format

After milestones are implemented, format the changed files with the project's own formatter/linter before gating. Detect what the project uses — do not assume Prettier.

**Detect, in this order (first match wins):**
1. **Project scripts** — check `package.json` for a `format`, `lint:fix`, or `lint` script (or the equivalent in a `Makefile`/`justfile`). Prefer these; they encode the project's intended config and file globs.
2. **Config files** — if no script exists, infer the tool from formatter/linter config at the repo root (e.g. `biome.json`, `.prettierrc*`, `.eslintrc*`, `ruff.toml`/`[tool.ruff]`, or an ecosystem manifest) and run that tool's idiomatic format/fix command.
Verify the tool is available before running it, and run it only on the changed files, scoped to the extensions it handles. If no formatter/linter is detected or the detected tool is not available, skip the format step — do not install or configure one.

### 5. Verify, review, hand off

Invoke `/gate` **once** for the whole set (feature mode — no PR argument), not per phase. It runs completeness verification against `.planning/STATE.md` and the code review **in parallel** and emits one verdict. A feature is complete only when `/gate` returns **READY** (VERIFY **PASS** and no Blocking findings).

If `/gate` returns **BLOCKED**, report the blockers with `file:line` evidence and stop.
On success, tell the user the gate passed and to run `/commit` then `/pr`.

## When to Go Back

If implementation reveals the plan is *structurally* wrong — a phase can't be sliced as planned, a dependency or API the plan assumed doesn't exist, or the chosen architecture doesn't fit — stop and tell the user to re-run `/plan` rather than improvising around a broken foundation. A `/gate` **BLOCKED** that stems from the plan being wrong (not a locally fixable defect) is the same signal.

