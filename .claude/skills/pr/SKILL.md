---
name: pr
description: >-
  User asks to "create a PR", "open a pull request", "push and create PR",
  or mentions "pull request" in context of creating one.
  Opens as draft by default (pass --ready for ready-for-review); supports --major and --fe to pick the PR body template;
  offers to transition the linked Jira ticket to "In Review".
  Not for: reviewing an existing PR (use /gate); not for: addressing PR review feedback (use /receiving-review).
argument-hint: "[optional: --major, --fe, --ready, target branch, or PR title]"
allowed-tools: Bash(git branch *, git log *, git diff *, git show *, git status *, git rev-list *, git push *, git fetch *, git remote *, gh repo *, gh pr *, acli *, printenv ATLASSIAN_HOST), Read, Grep, Glob, Edit(.planning/STATE.md)
disable-model-invocation: true
---

**Current branch:** !`git branch --show-current`
**Recent commits:** !`git log --oneline -5`

## Process

### 1. Pre-flight
Parse `$ARGUMENTS` for `--major`, `--fe`, `--ready`; treat a remaining branch name as the base (default `main`) and any remaining text as the PR title.

Then run `git fetch origin <base>` and stop with a one-line reason if any of these hold:
- The current branch is the base branch → ask the user to switch to a feature branch.
- `git rev-list --count origin/<base>..HEAD` is `0` → there is nothing to open a PR for.
- `gh pr view --json url` finds a PR for this branch → report its URL instead of creating another.

If `git status --porcelain` shows uncommitted changes, warn that they will not be in the PR and ask whether to continue.

Take the Jira ID from the current branch name (pattern `[A-Z][A-Z0-9]+-\d+`, e.g. `UN-1234-add-auth` → `UN-1234`). If the branch has none, ask for it. If the user has none, write `None` in the Jira section.

### 2. Prepare Body
Select template by flags:

| Flags          | Template                                 |
|----------------|------------------------------------------|
| (none)         | @references/minor-template.md            |
| `--major`      | @references/major-template.md            |
| `--fe`         | @references/frontend-minor-template.md   |
| `--fe --major` | @references/frontend-major-template.md   |

Include **every section, checkbox, and line** of the selected template verbatim — do not summarize. Fill Summary, Breaking Changes and Test Plan from `git log origin/<base>..HEAD` and `git diff origin/<base>...HEAD --stat`, not from the recent-commits list above, which can include commits already on the base or miss older branch commits. Tick only the **Type of Change** boxes that the commits and diff support. Leave every checklist and Impact Assessment box unticked: they confirm reviews, testing and tool use that only people can vouch for.

**Title:** use the title from `$ARGUMENTS` if one was given. Otherwise use `<JIRA-ID> <type>(<scope>): <description>` (types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`), e.g. `UN-1234 feat(skills): add new security skill`. If the branch has a single commit, reuse its subject.

`${ATLASSIAN_HOST}` in a template is a placeholder, not literal text: resolve it with
`printenv ATLASSIAN_HOST` and substitute the value before writing the PR body — including in the
preview shown at Step 3, so the user never approves a body containing the literal placeholder. If it
prints nothing, ask for the Atlassian tenant rather than guessing a hostname.

### 3. Preview Content

Show the generated PR title and full body to the user and wait for explicit approval before pushing.

### 4. Push & Create PR
Push branch and create PR as **draft** unless `--ready` is passed.

**Jira (optional):** If a Jira ID is detected and `acli` is available, offer to run `acli jira workitem transition --key <ISSUE_KEY> --status "In Review"`.

### 5. Record completion

If `.planning/STATE.md` exists and the Jira ID from the current branch matches an entry in it, update that row of the Tickets table: set Status to `Complete <ISO timestamp>` and PR to the URL just created. If no STATE.md or no matching entry, skip silently.
