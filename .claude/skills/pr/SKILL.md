---
name: pr
description: >-
  User asks to "create a PR", "open a pull request", or "push and create PR".
  Commits uncommitted changes first (via /commit), then opens as draft by default (pass --ready for ready-for-review); supports --major and --fe to pick the PR body template;
  asks whether to move the linked Jira ticket to its review status.
  Not for: reviewing an existing PR (use /gate); not for: addressing PR review feedback (use /receiving-review).
argument-hint: "[optional: --major, --fe, --ready, Jira ID, target branch, or PR title]"
allowed-tools: Bash(git branch *), Bash(git log *), Bash(git diff *), Bash(git show *), Bash(git status *), Bash(git rev-list *), Bash(git push *), Bash(git fetch *), Bash(git remote *), Bash(gh repo *), Bash(gh pr *), Bash(twg jira workitem transition *), Bash(printenv ATLASSIAN_HOST), Skill(commit), Read, Grep, Glob, Edit(.planning/STATE.md)
---

**Current branch:** !`git branch --show-current`

## Process

### 1. Pre-flight
Parse `$ARGUMENTS` for `--major`, `--fe`, `--ready`, and a standalone Jira ID; treat a remaining branch name as the base (default: the output of `gh repo view --json defaultBranchRef --jq .defaultBranchRef.name`) and any remaining text as the PR title.

Then run `git fetch origin <base>` and stop with a one-line reason if any of these hold:
- The current branch is the base branch → ask the user to switch to a feature branch.
- `gh pr list --head <current branch> --state open --json url` finds an open PR → report its URL instead of creating another. Merged or closed PRs do not count.

Take the Jira ID from the arguments, otherwise from the current branch name (pattern `[A-Z][A-Z0-9]+-\d+`). If neither has one, ask for it; if the user has none, write `None` in the Jira section and leave the ID out of the title.

If `git status --porcelain` shows uncommitted changes, commit them with the `commit` skill, passing the Jira ID, without asking whether to commit. Note any untracked files it leaves out for the final report.

Then, if `git rev-list --count origin/<base>..HEAD` is `0`, stop: there is nothing to open a PR for.

### 2. Prepare Body
Select template by flags:

| Flags          | Template                                 |
|----------------|------------------------------------------|
| (none)         | @references/minor-template.md            |
| `--major`      | @references/major-template.md            |
| `--fe`         | @references/frontend-minor-template.md   |
| `--fe --major` | @references/frontend-major-template.md   |

Read the selected template and include every section, checkbox, and line verbatim. Never drop the Type of Change or checklist sections, even for a small change or when earlier PRs in the repo lack them. Fill Summary, Breaking Changes and Test Plan from `git log origin/<base>..HEAD` and `git diff origin/<base>...HEAD --stat`. Before writing "None" under Breaking Changes, read the diff of any file that could change a public interface, schema, or config. Tick only the **Type of Change** boxes that the commits and diff support. Leave every checklist and Impact Assessment box unticked: they confirm reviews, testing and tool use that only people can vouch for.

**Title:** use the title from `$ARGUMENTS` if given; otherwise, if the branch has a single commit, its subject; otherwise summarize the commits. Whatever the source, make it fit `<JIRA-ID> <type>(<scope>): <description>`, adding only the parts that are missing.

Replace `${ATLASSIAN_HOST}` in the template with the output of `printenv ATLASSIAN_HOST`. If it prints nothing, ask for the Atlassian tenant.

### 3. Push & Create PR
Do not ask for approval of the title or body: push the branch and create the PR as soon as they are drafted, as **draft** unless `--ready` is passed. Then report the PR URL, title, full body, and any untracked files left out.

### 4. Record completion
If `.planning/STATE.md` exists and the Jira ID matches an entry in its Tickets table, set that row's Status to `Complete <ISO timestamp>` and PR to the new URL; otherwise skip silently.

### 5. Ask about Jira transition
If there is a Jira ID, list the statuses the ticket can move to; this call changes nothing: `twg jira workitem transition --id <ISSUE_KEY> -o json`.

Workflows name the review status differently, so pick the transition whose `toName` is "In Review" or "Review". Always ask whether to move the ticket there, naming the exact status, for draft PRs too. On yes, run `twg jira workitem transition --id <ISSUE_KEY> --transition-id <id> -o json`.

If neither status is listed, don't ask: report that the ticket has no review status to move to, with the statuses it does offer. If the ticket can't be read, report the error; the PR itself still stands.
