---
name: jira
description: >-
  User asks to "create a Jira ticket for this plan", "file this plan as a ticket", "create Jira tickets",
  "decompose into tickets", "file tickets from plan", "break plan into Jira", or mentions "Jira" in context
  of creating tickets from a plan. Requires an approved plan in .planning/STATE.md (redirects to /plan if missing).
  Files the whole plan as a single ticket in project UN (overridable), without asking for approval unless a
  possible duplicate is found or a tool fails.
  Not for: mentioning a Jira ticket ID as context for other work (use /plan or /feature); not for: transitioning or editing existing tickets.
argument-hint: "[PROJECT]"
allowed-tools: Read, Write(.planning/STATE.md), Write(.planning/tickets/*.md), Edit(.planning/STATE.md), Agent, Bash(twg jira workitem create *), Bash(twg jira workitem link workitem *), Bash(twg jira workitem link-types query *), Bash(twg --version)
---

## Input Handling

Default project: `UN`. Override via `$ARGUMENTS` (e.g., `/jira PROJ`).

### Pre-flight

1. **Check for plan**: Read `.planning/STATE.md` and extract the overall plan goal, each phase's goal and observable truths, and any external blockers.
   - If the file does not exist or contains no `#### Phase` headings → **stop** and redirect:
     > "No approved plan found. Run `/plan` first to create an implementation plan, then come back to `/jira` to file it as a ticket."
   - If `### Tickets` already lists a ticket ID, the plan was filed before. Show it and stop.
2. **Check twg availability**: run `twg --version`. If it fails, apply `.claude/rules/tool-reliability.md` — the proceed option here is **manual mode**: do §1, write the §2 description file and output it with the §1 draft for manual entry. Skip the duplicate check, creation, and §3. In §4, ask the user for the ID they created; if they don't have it yet, leave `### Tickets` unchanged rather than writing a placeholder ID.

---

## Process

Do not ask for approval at any step: draft, check, create and record the ticket in one pass, then report the result. The run pauses only for:
- **A possible duplicate** (§2.1).
- **A tool failure**, per `.claude/rules/tool-reliability.md` — except where a step defines its own recovery, which runs without pausing and is reported at the end: create rejected on `--parent` → retry without it (§2.3), link failure → keep the ticket (§3).

The only other question is manual mode's request for the created ticket ID (§4).

### 1. Draft

File the whole plan as **one ticket** covering every phase — never one per phase:
- **Summary**: reflects the overall plan goal
- **Type**: Task (default); Story if user-facing value
- **Acceptance criteria**: every observable truth across all phases, each listed once, in the order of the first phase that lists it
- **Dependencies**: external blockers from the plan, or "None" (phase-to-phase dependencies stay inside the ticket)

Show the draft (Summary, Type, acceptance-criteria count), then continue to §2.

### 2. Create Ticket

1. **Check for duplicates** — launch one `jira-explorer` agent with the project key and the drafted summary as its research question, asking for a duplicate sweep. If the plan's `**Source**:` line names a ticket ID, pass it too and ask for its type, status, and summary. A source ticket that is not an epic already covers this work, so treat it as a `possible duplicate` match.
   - **Any `possible duplicate` match** → **stop** before writing or creating anything. Show each match (key, summary, status) and the terms swept, then ask the user how to proceed:
     - **Use existing** — skip creation and §3, and record the chosen existing key and its summary in §4.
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

   Wrap file paths, commands, and globs in backticks so `*` characters inside them are treated as literal.

3. **Create the ticket**:
   ```bash
   twg jira workitem create --space <KEY> --type <TYPE> --summary "<SUMMARY>" \
     --description-file .planning/tickets/ticket.md --description-format markdown \
     [--labels <l>] [--parent <EPIC_ID>] -o json
   ```
   - **`--description-format markdown`** is required: twg defaults to HTML, which would garble the file.
   - **`--summary`**: plain text with no backticks, `$`, or double quotes — the shell would expand them and silently drop words from the title.
   - **`--parent`**: pass only when the plan's `**Source**:` line names an epic ID; otherwise omit it. **`--labels`**: only when the user supplies one. Never take either from duplicate-search results.
   - If creation is rejected because of `--parent`, retry without it, then link the epic in §3 and tell the user the epic **parent** field still needs setting in Jira (a link is not epic parentage).

   Record the returned key; never re-run `create` once a key has been returned. If the command fails without a clear rejection (a timeout, for example), the ticket may still exist: have `jira-explorer` search for the summary before retrying.

### 3. Link to Epic (only for the `--parent` fallback)

Skip unless §2 fell back from `--parent`. Otherwise:

```bash
twg jira workitem link workitem --id <NEW_KEY> --target-id <EPIC_ID> --link-type-id Relates -o json
```

- If the type is rejected, list valid ones with `twg jira workitem link-types query`.
- On failure, do not pause: keep the ticket, finish §4, and tell the user to add the link in Jira.

### 4. Present Manifest

Output the manifest and store it in `.planning/STATE.md` under the existing `### Tickets` heading:

| Ticket ID | Summary | Branch Name | Status | PR |
|-----------|---------|-------------|--------|----|
| UN-1234 | ... | UN-1234-short-description | Open | — |

- **Branch Name**: `<ID>-<3–5 word kebab-case summary>`.
- **Status**: `Open` for a newly created ticket; for **Use existing**, the status `jira-explorer` reported.
- If `STATE.md` has no `### Tickets` heading, append one at the end of the file.
