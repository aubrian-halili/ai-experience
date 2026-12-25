---
name: commit
description: >-
  User asks to "commit", "create a commit", "commit my changes", "stage and commit", or asks to run "git commit".
  Enforces the project convention "<JIRA-ID> <type>(<scope>): <description>" (Jira ID extracted from the current branch)
  and commits directly without asking for confirmation.
  Not for: creating a pull request (use /pr).
argument-hint: "[optional commit message or scope]"
allowed-tools: Bash(git *), Read, Grep, Glob
---

**Current branch:** !`git branch --show-current`
**Recent commits:**
!`git log --oneline -3`
**Arguments:** $ARGUMENTS

## Project rule

Commit messages must follow `<JIRA-ID> <type>(<scope>): <description>` — extract the Jira ID from the current branch name. See `.claude/rules/git-conventions.md`.

- **On `main`/`master`:** stop. Do not commit; ask for a Jira ID and offer to create a `<JIRA-ID>-<feature-description>` branch first.
- **Branch name has no Jira ID:** ask for one before drafting.

## Process

### 1. Analyze & Draft

Draft the message from `git diff --staged`. If nothing is staged, stage all modified tracked files with `git add -u` and list them; if there are only untracked files, show `git status` and ask what to stage. If arguments were given and are a single word, use it as the scope; otherwise use it as the description — either way, still apply the full `<JIRA-ID> <type>(<scope>):` format.

### 2. Commit

Commit immediately — do not ask for approval of the message. Then show the result with `git log --oneline -1`.
