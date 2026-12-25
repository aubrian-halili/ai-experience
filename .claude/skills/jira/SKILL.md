---
name: jira
description: >-
  User asks to "create Jira tickets", "decompose into tickets", "file tickets from plan",
  "break plan into Jira", or mentions "Jira" in context of creating tickets from a plan.
  Requires an approved plan in .planning/STATE.md (redirects to /plan if missing). Files the whole plan as a single ticket.
  Defaults to project UN (overridable); creates the ticket without asking for approval unless a possible duplicate is found; uses acli when available, otherwise emits copy-ready content.
  Not for: mentioning a Jira ticket ID as context for other work (use /plan or /feature); not for: transitioning or editing existing tickets.
argument-hint: "[PROJECT]"
allowed-tools: Read, Write(.planning/STATE.md), Write(.planning/tickets/*.md), Write(.planning/tickets/*.json), Edit(.planning/STATE.md), Agent, Bash(acli jira workitem search *, acli jira workitem view *, acli jira workitem create *, acli jira workitem edit *, acli jira workitem link *, acli --version, python3 .claude/skills/jira/scripts/build-workitem.py *)
---

## Input Handling

Default project: `UN`. Override via `$ARGUMENTS` (e.g., `/jira PROJ`).

### Pre-flight

1. **Check for plan**: Read `.planning/STATE.md` and extract the overall plan goal, each phase's goal and observable truths, and any external blockers.
   - If the file does not exist or contains no `#### Phase` headings → **stop** and redirect:
     > "No approved plan found. Run `/plan` first to create an implementation plan, then come back to `/jira` to file it as a ticket."
   - If `### Tickets` already lists a ticket ID, the plan was filed before. Show it and stop.
2. **Check acli availability**: run `acli --version`. If unavailable, tell the user and switch to **manual mode**: do §1, write the §2 description file and output it with the §1 draft for manual entry. Skip the duplicate check, payload build, creation, and §3. In §4, ask the user for the ID they created; if they don't have it yet, leave `### Tickets` unchanged rather than writing a placeholder ID.

---

## Process

Do not ask for approval at any step: draft, check, create and record the ticket in one pass, then report the result. Only a possible duplicate (§2.1) or a tool failure (`.claude/rules/tool-reliability.md`) pauses the run.

The whole plan is always filed as **one ticket** — never one per phase.

### 1. Draft

Draft a single ticket covering every phase:
- **Summary**: reflects the overall plan goal
- **Type**: Task (default); Story if user-facing value
- **Acceptance criteria**: every observable truth across all phases, each listed once, in the order of the first phase that lists it
- **Dependencies**: external blockers from the plan, or "None" (phase-to-phase dependencies stay inside the ticket)

Show the draft (Summary, Type, acceptance-criteria count) and continue straight to §2 without waiting for confirmation.

### 2. Create Ticket

1. **Check for duplicates** — launch one `jira-explorer` agent with the project key and the drafted summary as its research question, asking for a duplicate sweep.
   - **No `possible duplicate` match** → continue to step 2 without asking.
   - **Any `possible duplicate` match** → **stop** before writing or creating anything. Show each match (key, summary, status) and the terms swept, then ask the user how to proceed:
     - **Use existing** — skip creation and skip §3, and record the chosen existing key and its summary in §4.
     - **Create anyway** — continue to step 2.
     - **Cancel** — stop the run; leave `### Tickets` unchanged.
   - On a `### Tool Failure`, apply `.claude/rules/tool-reliability.md`; "proceed" means create anyway, stating that duplicate detection did not run.
2. **Write the description** to `.planning/tickets/ticket.md`, using this template verbatim:
   ```
   ## Summary
   <1–2 sentence problem statement from the overall plan goal>

   ## Acceptance Criteria
   - <observable truth 1>
   - <observable truth 2>

   ## Dependencies
   - <external blocker or "None">

   ## Suggested Priority
   <Critical|High|Medium|Low> — <brief justification>
   ```
   Default to `Medium`; go higher only when the plan's goal or blockers state urgency, and cite that as the justification.

   **Stay inside the supported constructs** — headings, `- ` bullets, paragraphs, `` `inline code` ``, and `[label](url)` links. No `**bold**`, `*italic*`, `~~strike~~`, `__underline__`, or raw HTML; wrap file paths, commands, and globs in backticks so `*` characters inside them are treated as literal.

3. **Build the work item payload** — `acli` stores plain text verbatim (raw markdown renders as literal `##` and `-`), so convert the description to ADF:
   ```bash
   python3 .claude/skills/jira/scripts/build-workitem.py .planning/tickets/ticket.md \
     --project <KEY> --type <TYPE> --summary "<SUMMARY>" \
     [--label <l>] [--parent <ID>] \
     > .planning/tickets/ticket.json
   ```
   - **`--parent`**: pass only when the plan's `**Source**:` line names an epic ID; otherwise omit it. **`--label`**: only when the user supplies one. Never take either from duplicate-search results.
   - **`--parent`** maps to acli's `parentIssueId`, which its schema documents as sub-task only. Passing an epic as the parent of a Story or Task is untested — if creation fails on it, retry without `--parent`, then add a `Relates` link to the epic in §3 and tell the user the epic **parent** field still needs setting in Jira (a link is not epic parentage).

   On non-zero exit (reason on stderr), apply `.claude/rules/tool-reliability.md` — the proceed option here is creating with a plain-text `--description`, stating that the ticket body will not render.

4. **Create via acli**:
   - Run `acli jira workitem create --from-json .planning/tickets/ticket.json` with no other flags — in particular **not `--priority`**, which is not a valid flag (priority stays as the "Suggested Priority" section in the description).
   - Record the key it returns. If the create fails, apply `.claude/rules/tool-reliability.md`. Never re-run `create` once a key has been returned.

### 3. Link to Epic (only for the `--parent` fallback)

Skip unless §2 fell back from `--parent`. Write `.planning/tickets/links.json` (Write tool) as a bare array, then create the link:

```json
[
  { "outwardIssue": "UN-1000", "inwardIssue": "UN-1234", "type": "Relates" }
]
```

```bash
acli jira workitem link create --from-json .planning/tickets/links.json --yes
```

- If the type is rejected, list valid ones with `acli jira workitem link type`.
- On failure leave the ticket in place — the user can add the link in Jira without redoing creation.

### 4. Present Manifest

Output the manifest and store it in `.planning/STATE.md` under the existing `### Tickets` heading:

| Ticket ID | Summary | Branch Name | Status | PR |
|-----------|---------|-------------|--------|----|
| UN-1234 | ... | UN-1234-short-description | Open | — |

- **Branch Name**: `<ID>-<3–5 word kebab-case summary>` (per `.claude/rules/git-conventions.md`).
- **Status**: `Open` for a newly created ticket; for **Use existing**, the status `jira-explorer` reported.
- If `STATE.md` has no `### Tickets` heading, append one at the end of the file.
