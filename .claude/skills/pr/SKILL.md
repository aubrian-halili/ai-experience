---
name: pr
description: >-
  User asks to "create a PR", "open a pull request", or "push and create PR".
  Opens as draft by default (pass --ready for ready-for-review); supports --major and --fe to pick the PR body template;
  offers to transition the linked Jira ticket to "In Review".
  Not for: reviewing an existing PR (use /gate); not for: addressing PR review feedback (use /receiving-review).
argument-hint: "[optional: --major, --fe, --ready, target branch, or PR title]"
allowed-tools: Bash(git branch *), Bash(git log *), Bash(git diff *), Bash(git show *), Bash(git status *), Bash(git rev-list *), Bash(git push *), Bash(git fetch *), Bash(git remote *), Bash(gh repo *), Bash(gh pr *), Bash(acli *), Bash(printenv ATLASSIAN_HOST), Read, Grep, Glob, Edit(.planning/STATE.md)
---

**Current branch:** !`git branch --show-current`

## Process

### 1. Pre-flight
Parse `$ARGUMENTS` for `--major`, `--fe`, `--ready`; treat a remaining branch name as the base (default `main`) and any remaining text as the PR title.

Then run `git fetch origin <base>` and stop with a one-line reason if any of these hold:
- The current branch is the base branch → ask the user to switch to a feature branch.
- `git rev-list --count origin/<base>..HEAD` is `0` → there is nothing to open a PR for.
- `gh pr view --json url` finds a PR for this branch → report its URL instead of creating another.

If `git status --porcelain` shows uncommitted changes, warn that they will not be in the PR and ask whether to continue.

Take the Jira ID from the current branch name (pattern `[A-Z][A-Z0-9]+-\d+`). If the branch has none, ask for it; if the user has none, write `None` in the Jira section.

### 2. Prepare Body
Select template by flags:

| Flags          | Template                                 |
|----------------|------------------------------------------|
| (none)         | @references/minor-template.md            |
| `--major`      | @references/major-template.md            |
| `--fe`         | @references/frontend-minor-template.md   |
| `--fe --major` | @references/frontend-major-template.md   |

Include every section, checkbox, and line of the selected template verbatim. Fill Summary, Breaking Changes and Test Plan from `git log origin/<base>..HEAD` and `git diff origin/<base>...HEAD --stat`. Tick only the **Type of Change** boxes that the commits and diff support. Leave every checklist and Impact Assessment box unticked: they confirm reviews, testing and tool use that only people can vouch for.

**Title:** the title from `$ARGUMENTS` if given; otherwise, if the branch has a single commit, its subject; otherwise `<JIRA-ID> <type>(<scope>): <description>`.

Replace `${ATLASSIAN_HOST}` in the template with the output of `printenv ATLASSIAN_HOST`. If it prints nothing, ask for the Atlassian tenant.

### 3. Push & Create PR
Do not ask for approval of the title or body: push the branch and create the PR as soon as they are drafted, as **draft** unless `--ready` is passed. Then report the PR URL, title, and full body.

**Jira (optional):** If a Jira ID is detected and `acli` is available, offer to run `acli jira workitem transition --key <ISSUE_KEY> --status "In Review"`.

### 4. Record completion
If `.planning/STATE.md` exists and the Jira ID from the current branch matches an entry in its Tickets table, set that row's Status to `Complete <ISO timestamp>` and PR to the new URL; otherwise skip silently.
