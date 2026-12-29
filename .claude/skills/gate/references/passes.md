# Specialized Review Passes (the `/review` procedure)

The quality building block of `/gate` and the single source of truth for the review fan-out.

> **Requires the `Agent` tool — dispatch these passes from a main loop.** A spawned agent cannot
> spawn its own subagents. If you are a spawned subagent (no `Agent` tool), STOP and report that the
> review must be run from the main loop — do **not** perform the passes inline, which collapses them
> into a surface scan and misses cross-file divergence and DB-schema issues.

## Provenance and citations (dispatcher-owned)

Stage-1 sub-agents have only `Read`/`Grep`/`Glob` — they cannot run `git blame` and may cite a
`file:line` lifted from a diff hunk header or a sibling file. Before folding any finding into the
verdict, run `git blame -L <start>,<end> <file>`: report the finding only if the lines are introduced
by this change (lines shown as `Not Committed Yet` count, and so does every line of an untracked
file — `git blame` cannot read those), and **drop or repair** any finding whose range doesn't exist
or doesn't match the cited code.

Three exceptions keep a finding on older lines: the change made them **stale** (a comment or doc that
now misdescribes behaviour the change altered); the change **worsened** the risk there — then
re-anchor the finding on the line in this change that worsens it; or the change **removed** code they
relied on (a guard, check, or test) — `git blame` cannot show a deletion, so confirm it in the diff,
then cite the surviving line and quote the deleted code. A dropped finding that still matters for
go-live gets one line of context in the verdict, not a finding.

## `--refactor`

When the caller passes `--refactor`, perform a Clean Code & SOLID-focused review with concrete Edit
suggestions (e.g. `src/auth/ --refactor`).

## What every pass returns

Include this block verbatim in the brief to **every** Stage-1 and Stage-2 agent.

> For every finding, return `file:line`, the suggested fix, and:
>
> - **Impact** — what concretely goes wrong if it is not addressed: the scenario, the inputs or
>   state, and who notices (a customer, on-call, a reviewer, or nobody). "Inconsistent with
>   siblings" is not an impact; say what the inconsistency causes.
> - **Likelihood** — how often that scenario occurs and under what conditions, with evidence where
>   possible (code path, data, config).
> - **Why in this change** — whether this change introduced the risk, made it worse, or merely sits
>   next to it. Risks older than the change are context, not findings, unless the change worsened them.
> - **Cost of the fix** — what the fix adds, and especially whether it adds a mechanism
>   (transaction, error path, cache, outcome, helper) or only edits a doc, test or type. Name any
>   written repo rule the fix must follow.
> - **Confidence** — what you verified, and what you assume.
>
>
> For a finding you would rate **Blocking**, also return:
>
> - **Failure path** — the starting input or state, each step through the code with `file:line`,
>   and the observable result.
> - **Fix sketch** — the change as a short diff, or a numbered step list when it spans files, plus
>   the test or command that would fail today and pass after the fix.
>
> **A finding that cannot state a concrete impact is dropped, not downgraded** — leave it out.
> Severity follows from impact × likelihood: **Blocking** is a likely, concrete harm, a correctness
> bug, or a broken written repo rule. Do not raise severity because a fix is easy, and do not lower
> it because a fix is hard.

The dispatcher drops any returned finding missing an Impact before it reaches the verdict, and writes
every finding that stays Blocking per **Blocking finding** in `templates.md`.

## Stage 1 — concurrent (one message, parallel `Agent` calls)

These agents cannot run git, so a range alone tells them nothing. Give every pass the absolute path
of a saved diff file, plus the paths of any untracked files to read whole. `/gate` saves its diff in
its §2; for `/review`, save the scope its SKILL.md sets with `git diff … --output=<file>` outside the
repo, or pass only the file paths for a whole-file review.

- **`code-quality-reviewer`** — one call per dimension (the agent takes one per invocation): type
  safety, error handling, test coverage, performance, documentation; the documentation call also
  applies **Comment noise** below.
- **`security-scanner`** — one call per threat category (the agent takes one per invocation):
  Injection & Input, Auth & Access, Data & Crypto, Config & Dependencies.
- **`code-explorer`** — find 2-3 existing siblings of the same archetype as the changed code (e.g.
  another route handler, another migration, another React hook). Compare the new code against them
  and report **unjustified divergence** — where the new code departs from the established sibling
  pattern without a reason evident in the diff. For each divergence, return the sibling's pattern
  (`file:line`) and the divergent code (`file:line`). If no sibling exists (new/greenfield, first of
  its archetype), say so.
- **`database-explorer`** — **only when the diff touches persisted data** (migrations, schema, ORM
  models, raw/ORM queries, named entities mapping to tables). Pass it the concrete schema questions
  the diff raises (e.g. "does `r_client_score` have an `isactive` column, and how does the sibling
  repository filter it?"). Skip otherwise and note the skip in the verdict.

## Comment noise

Covers only comments **added or modified by the diff**; pre-existing comments on untouched lines are
out of scope.

Flag a comment when it earns nothing the code does not already say:

- **Narrates the change** — `// added for UN-1234`, `// new logic`, `// was: ...`, commented-out code
  left behind.
- **Duplicates a nearby comment** — the same explanation on the caller and the callee, or once per
  branch of the same `if`.
- **Is stale** — describes behavior the diff changed, or references a renamed/removed symbol.
- **Restates the code or labels self-evident structure** — `// increment counter`, `// imports`,
  banner separators.

When in doubt, keep the comment.

Report each with `file:line`, the comment text, `delete` or a shorter replacement, and the assessment
above. Its impact must be concrete (a duplicate that will drift from its twin, a narration that will
outlive the ticket); one whose only cost is length is dropped. Severity
is Non-blocking — except a *stale* comment that misdescribes current behavior, which is Blocking when
it would mislead a maintainer.

## Stage 2 — depends on `code-explorer`

- **`code-architect`** (focus: Minimal Changes) — by `code-explorer`'s result:
  - **Divergences flagged** — one `code-architect` per divergence (concurrently) with the existing
    sibling pattern and the divergent code; it produces a concrete realignment suggestion.
  - **No sibling exists** — dispatch one `code-architect` with the new code and no prior pattern; it
    produces the recommended pattern from first principles for the code and future siblings to match.
  - **Siblings exist with no unjustified divergence** — skip; note that the new code aligns with
    established patterns.

Fold `code-architect`'s realignment suggestions into the divergence findings, then present using
`templates.md`.

## Re-runs (targeted)

A `/gate` re-run reviews the **fix diff** and dispatches only the passes whose dimension that diff
touches. Get it by comparing the previous run's saved gate diff with this run's:
`git diff --no-index <previous file> <this run's file>`, plus any untracked file edited since the
last verdict. This isolates the fixes even when the whole feature is uncommitted. If the previous
file is gone, treat the run as a first run. Give each dispatched pass both the fix diff and this run's
gate diff. **Completeness always runs**, against the full gate diff.

| Pass | Dispatch on a re-run only if the fix diff… |
|------|---------------------------------------------|
| `code-quality-reviewer` — type safety | changes a type, signature, or cast |
| `code-quality-reviewer` — error handling | adds or changes a throw, catch, error path, retry, or log level |
| `code-quality-reviewer` — test coverage | changes behaviour in source, or changes tests |
| `code-quality-reviewer` — performance | touches a loop, query, I/O, or a hot path |
| `code-quality-reviewer` — documentation | adds or changes a comment, docstring, or doc |
| `security-scanner` (any category) | touches input handling, auth, logging, or config |
| `code-explorer` → `code-architect` | adds a new function, file, or mechanism with siblings to compare |
| `database-explorer` | touches persisted data (same trigger as Stage 1) |

Name every skipped pass and the reason in the verdict (e.g. `security-scanner — fix touched only a
doc comment`). When unsure whether the fix touches a dimension, dispatch it.
