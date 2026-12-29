---
name: feature
description: >-
  Implements an approved plan through test-driven milestones, then gates completion with /gate (READY)
  and hands off to the user for /commit and /pr. Run explicitly as /feature after /plan and /jira, when
  the user wants the planned work built ("implement the plan", "build the feature").
  Requires an approved plan in .planning/STATE.md containing a Jira ticket ID; branches off main automatically if needed.
  Not for: planning (use /plan); not for: creating tickets (use /jira).
allowed-tools: Read, Grep, Glob, Write, Edit, Agent, Skill, Bash(npm *), Bash(npx *), Bash(node *), Bash(git *), Bash(make *), Bash(twg jira workitem get *)
disable-model-invocation: true
---

**Current branch:** !`git branch --show-current`

## Process

### 1. Pre-flight

**Gate 1 — Plan required:** If `.planning/STATE.md` is missing, stop and tell the user to run `/plan` then `/jira`. Otherwise load it.

**Gate 2 — Jira ticket ID:** Extract the ticket ID from the Tickets section of STATE.md. If there are several, ask which one this run targets (it names the branch). If none, stop and tell the user to run `/jira`, then re-run.

**Gate 3 — Branch:** If on `main` or `master`, run `git pull --ff-only`, then create and switch to the ticket's **Branch Name** from the Tickets table (if that column is missing, derive it per git conventions). Do not ask for approval; report the branch name. If on any other branch whose name lacks the ticket ID, ask whether to continue there or branch from `main`.

**Fetch requirements:**
- Run `twg jira workitem get <TICKET_ID> --fields summary,description,status,issuetype,parent,issuelinks` and read scope, requirements, and acceptance criteria.
- Cross-reference them with the plan's Definition of Done and phases. If scope diverges, pause for user resolution.
- If `twg` fails, the tool-reliability "proceed" option means implementing against the plan's Definition of Done only, and the hand-off must say the ticket's acceptance criteria were not cross-checked.

### 2. Implement

Break each plan phase into milestones and record them in STATE.md's **State** section under `### Milestones`, grouped by phase, using `@references/templates.md`. **Preserve the plan's vertical slicing:** each milestone keeps its phase shippable end-to-end (schema → logic → interface for that slice); never split a phase into a horizontal layer that leaves it half-wired until a later milestone.

**Resume.** If STATE.md already records progress, continue from it: skip `Complete` phases, and pick up an `In Progress` phase at its first unchecked milestone. If a `Pending` phase already has milestones, re-derive them from the current plan, because `/plan` resets a phase to `Pending` when it changes and the old checkmarks no longer count.

STATE.md is the tracker (not a task-tracking tool). Update the State Progress table as each phase moves through `In Progress` → `Complete`. Mark a phase `Complete` only when all its milestones are checked off and every item in the plan's **Verification** list for that phase passes. If an item cannot be run here, say so in the phase's Notes and in the hand-off.

**Default scope — all phases.** Implement every phase before §3, without pausing for approval between phases. Narrow this only when the user asks (e.g. "just phase 1").

**Unverified assumptions.** Before implementing a phase, run the recorded check for each item in the plan's **Unverified** list that affects it. If an assumption is false and breaks the phase's design, follow **When to Go Back**; if the effect is local, adapt and report it in the hand-off. If it still cannot be checked, continue and list it as unverified in the hand-off.

**Cross-repo references.** Before implementing a phase, read the files STATE.md's **References** table lists for it, using the read recipes in `~/.claude/skills/git-repos/references/org-and-guardrails.md`. Put the relevant pattern in the worker's brief, since the worker cannot read other repos.

**Look it up before asking.** When you are about to ask the user how something works or is usually done (a convention, contract, config, or integration detail), check this repo and **References** first, then launch `git-repos-explorer` with the question. If it finds the answer, follow it, add the file to **References**, and name the source in the hand-off. Ask only when the search finds nothing or the examples conflict, and say what was searched. Decisions about scope, requirements, or preference still go to the user.

For each milestone:
- **Independent milestones** — dispatch an `implementation-worker` agent per its task contract. The brief must tell it to remove orphaned imports/vars caused by the change but leave pre-existing dead code alone, and to apply the comment discipline below.
  - The worker's worktree starts from the remote's default branch by default, so assume it has none of the feature branch's work, committed or not. Dispatch one only for a milestone that neither touches nor depends on anything changed on the feature branch; implement the others inline.
  - The worker does not commit. When it returns, copy its changes onto the feature branch: `git -C <worktree> add -A && git -C <worktree> diff --cached --binary | git apply`. If the patch does not apply, or the worker reports any criterion as FAIL, finish the milestone inline before checking it off.
  - Once the milestone is checked off, remove that worker's worktree with `git worktree remove --force <worktree>` (run `git worktree unlock <worktree>` first if git reports it locked). Claude Code keeps worktrees that hold uncommitted changes, so it will not clean these up itself.
- **Sequential milestones** — implement inline, in order.

**Comment discipline.** Do not narrate the change (`// added for UN-1234`, `// new logic`) or label self-evident structure (`// imports`, `// constructor`, banner separators). Remove redundant or stale comments only on lines the milestone already changes; leave unrelated pre-existing comments alone.

**Checkpoint commits — opt-in only.** If the user asked for per-phase commits, commit each phase on the feature branch (message per git conventions) once its milestones pass verification. Otherwise do not commit; §4 hands off to `/commit`.

### 3. Format

Format the changed files with the project's own formatter/linter. Do not assume Prettier. First match wins:
1. **Project scripts** — a `format`, `lint:fix`, or `lint` script in `package.json` (or the `Makefile`/`justfile` equivalent).
2. **Config files** — infer the tool from formatter/linter config at the repo root (e.g. `biome.json`, `.prettierrc*`, `.eslintrc*`, `ruff.toml`/`[tool.ruff]`) and run its idiomatic format/fix command.

Verify the tool is available, then run it only on changed files with extensions it handles. If nothing is detected or the tool is unavailable, skip this step. Do not install or configure one.

### 4. Gate and hand off

Before gating, run `git add -N <paths>` on the uncommitted new files this run created, naming each path. `/commit` stages with `git add -u`, which would otherwise leave them out of the commit.

Invoke `/gate` **once** for the whole feature (feature mode, no PR argument), not per phase. The feature is complete only when it returns **READY**.

If the user narrowed the run and phases remain unbuilt, still invoke `/gate` with no argument, but first state that its completeness requirements are only the **Observable Truths Satisfied** of the phases built so far. The hand-off must list the remaining phases and not call the feature complete.

- **BLOCKED** → report the blockers and stop; do not fix and re-gate on your own.
- **READY** → tell the user the gate passed and to run `/commit` then `/pr`.

## When to Go Back

If implementation shows the plan is *structurally* wrong (a phase can't be sliced as planned, an assumed dependency or API doesn't exist, or the chosen architecture doesn't fit), stop and tell the user to re-run `/plan` rather than improvising around a broken foundation. A `/gate` BLOCKED caused by the plan rather than a locally fixable defect is the same signal.
