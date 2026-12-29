---
name: gate
description: >-
  End-to-end merge-readiness gate for a PR or a planned feature: checks out the PR, derives
  requirements, runs completeness verification and code review in parallel, and emits one
  READY/BLOCKED verdict (reports only — fixes blockers only when asked). Use when the user asks
  to "review this PR", "is this ready to merge", "check this PR / feature", "gate this", "re-gate"
  or "run the gate again" after fixes, or wants a feature gated before handoff.
  Not for: standalone completeness check (use /verify); standalone quality review of local code (use /review);
  addressing PR review feedback (use /receiving-review).
argument-hint: "[PR number/URL, or nothing to gate the current feature]"
allowed-tools: Bash(git *), Bash(gh *), Bash(npm test *), Bash(npx jest *), Bash(npx vitest *), Bash(npx tsc *), Bash(npx eslint *), Read, Grep, Glob, Agent, AskUserQuestion
---

**Current branch:** !`git branch --show-current`
**Working tree:** !`git status --porcelain | head -1 | grep -q . && echo dirty || echo clean`

ultrathink

## Mode detection

| Input | Mode | Requirements source |
|-------|------|---------------------|
| PR number or URL | **PR** | PR description (derived in §PR mode) |
| (none) + `.planning/STATE.md` exists | **Feature** | `.planning/STATE.md` Definition of Done |
| Anything else, or (none) + no `.planning/STATE.md` | Ask the user which PR number or feature to gate, then re-enter |

When invoked at user level, resolve `references/...` against `~/.claude/skills/gate/references/`
($HOME, not the repo working directory).

**Re-run** = this conversation already holds a gate verdict for the same PR or feature; otherwise
it is a first run. If that verdict's **Gated at** SHA is no longer in the conversation (e.g. after
compaction), treat it as a first run. Before every re-run, run the **Pre-regate sweep** below and
do not re-gate until it is clean.

## PR mode

### 1. Pre-flight

- If given a URL, check that its owner/repo matches `git remote get-url origin`. If it does not, stop
  and tell the user to run the gate from a checkout of that repo.
- Refuse if the working tree is dirty (see **Working tree** above) — stop and report. On a re-run,
  uncommitted changes that are this session's fixes for the previous verdict are expected; keep them.
- `gh pr view <number> --json state,isDraft,author,labels,baseRefName,headRefName,title,body`
- **Stop conditions** (report and stop): `state` is not `OPEN`; bot author (e.g. `dependabot`, `renovate`).
  Draft PRs are gated normally — `/pr` opens every PR as a draft by default.

### 2. Fetch PR locally

- If `pr-<number>` already exists locally: `git fetch origin "pull/<number>/head"`, then `git log FETCH_HEAD..pr-<number> --oneline` — any local-only commits → stop and report, unless this is a re-run and they are this session's fixes: then skip the fast-forward and gate the local branch (if `FETCH_HEAD` also has commits the local branch lacks, stop and report the divergence).
- `git fetch origin "pull/<number>/head:pr-<number>"` (creates, fast-forwards, or no-ops), then `git checkout pr-<number>`. If already on `pr-<number>`, use `git merge --ff-only FETCH_HEAD` instead — git refuses to fetch into the checked-out branch.
- `git fetch origin <baseRefName>`, then save the **gate diff** with
  `git diff --merge-base origin/<baseRefName> --output=<file>`. Name the file
  `gate-<PR number or branch>-run<N>.diff` (N = 1 on the first run) and put it in the session
  scratchpad or another directory outside the repo. The diff compares the working tree with the merge
  base, so commits that landed on the base after branching do not appear as reversals. It omits
  untracked files; list those with `git ls-files --others --exclude-standard`.

### 3. Derive requirements

- Extract the requirements from the PR `title` + `body`. They are sufficient only if they state what
  the change should *do*: observable behavior, scope, or linked acceptance criteria. A bare title,
  "WIP", or an unfilled template is **not** sufficient.
- If insufficient → ask via `AskUserQuestion` before proceeding; never infer scope from the diff.

### 4. Gate (parallel)

Dispatch from **this (main) loop**, all in **one message** (see the nesting rule in
`references/passes.md`). On a re-run, dispatch only what **Re-runs** in `references/passes.md` selects.

- **Completeness** — one `general-purpose` `Agent` call following `references/completeness.md`, given the derived requirements **and the gate diff file and untracked-file list from §2**.
- **Review — Stage 1** — every Stage 1 pass from `references/passes.md`, one `Agent` call each.

Then **Review — Stage 2** per `references/passes.md` (depends on `code-explorer`).

### 5. Provenance and verdict (hard step)

Run **Provenance and citations** from `references/passes.md` on **every** finding before it enters
the verdict, then combine completeness, the surviving review findings, and the merge state below into
one verdict using `references/templates.md`.

**Merge state** (PR mode only, on every run including re-runs) — read it just before the verdict, so CI
has had time to finish: `gh pr view <number> --json headRefOid,mergeable,statusCheckRollup`

- `mergeable` is `CONFLICTING` → blocker. `UNKNOWN` means GitHub is still computing it: retry once
  after a few seconds, then note it as unknown.
- Any check whose `conclusion` or `state` is `FAILURE`, `ERROR`, `TIMED_OUT`, `CANCELLED`,
  `STARTUP_FAILURE` or `ACTION_REQUIRED` → blocker; name the check and link it.
- Pending checks, or no checks at all → note them; they do not block.
- If the gated code has fixes that are not pushed (local `HEAD` differs from `headRefOid`, or there are
  uncommitted changes), these results describe the old code. Say so. A failed check still blocks unless
  the sweep ran the same check locally and it passed.

## Feature mode

If the current branch name has a ticket ID that is not in the Tickets table of `.planning/STATE.md`, the plan may be left over from other work: ask whether to gate against it, unless the user already confirmed that in this conversation. Skip this check if the table is empty or missing.

No checkout (already on the feature branch). Dispatch using the **same topology as §4–§5**, with three deltas: there is no merge state to read, completeness runs `references/completeness.md` against the **Definition of Done / Observable Truths** in `.planning/STATE.md`, and the gate diff is saved as in §2 with `main` as the base (run `git fetch origin main` first). If `STATE.md` has no Definition of Done or Observable Truths, apply the §3 sufficiency rule and ask.

## Combined verdict

**READY** only when completeness is **PASS**, review has no Blocking findings, *and* (PR mode) the
merge state has no blocker; otherwise **BLOCKED** (rule and severity in `references/templates.md`).

A pass that errors, times out, or returns no report has **failed**, not come back clean: name it under
**Passes skipped / failed**, and the verdict is BLOCKED until it is re-run or the user explicitly
accepts the gap.

## Triage

After the verdict, put every **Non-blocking** and **Optional** finding in the **Triage** table in
`references/templates.md`. Copy the assessment from the pass; do not re-word it into something
stronger. The recommendation is one of:

- **Fix now** — concrete impact on this change, *and* a local fix (doc, test, type) that adds no
  mechanism and has been checked against the repo's written conventions.
- **Follow-up** — real impact, but the fix adds a mechanism, reaches beyond this change's scope, or
  touches older code. Once the user accepts it, record it where the repo tracks follow-ups (ADR
  follow-ups, an INDEX, or a ticket) — **never as code in this branch**.
- **Ignore** — no concrete impact, already covered, or style the repo does not enforce. Say which.

Each recommendation gets one sentence of reasoning that refers to the **impact**, not to the
reviewer's wording. **Never offer "apply all"**, and never bundle triage items into the blocker fixes.

## Fixing blockers (this session included)

The gate ends at the verdict: do not start fixing on your own — fix blockers only when the user asks,
and then follow these rules.

- Fix the defect at the **smallest scope** that removes it. Do not add a mechanism (transaction,
  error path, cache, outcome, helper) to fix a doc or a test.
- **Before changing behaviour**, find the repo's written rule for that kind of code (where lock waits
  are bounded, which layer catches what, how errors are wrapped) and follow it. If none exists, say so.
- If two fixes touch the **same code path**, reason about how they interact before writing either.

## Pre-regate sweep

For every identifier, log message, alarm level, outcome or status name, and behaviour the fixes changed:

- grep `src/`, `tests/`, `docs/` and planning files (`.planning/`, ADRs) — or the repo's equivalents —
  and read each comment or doc that states the **old** behaviour;
- check renamed symbols have no old references, and no JSDoc/docstring got detached from its
  declaration;
- read the fix diff once as a reviewer would;
- run compile, lint on the changed files, and the relevant tests.

Report the sweep in one line (e.g. `Sweep: 4 terms grepped, 1 stale comment fixed, tsc + eslint +
12 tests green`).

## Convergence guard

- If a re-run's Blocking findings come from code added to address the **previous** run's findings,
  stop before fixing them. Report it to the user as a **process problem**, and propose **reverting**
  that code rather than patching it.
- After **two consecutive BLOCKED** runs, also ask whether the plan itself needs revisiting
  (`/feature` → "When to Go Back").

## Related Skills

- `/verify`, `/review` — thin shims over `references/completeness.md` and `references/passes.md`; invoke them directly for a single dimension.
- `/receiving-review` — after the gate, to address reviewer feedback.
- `/feature` — "When to Go Back", for the convergence guard's plan check.
