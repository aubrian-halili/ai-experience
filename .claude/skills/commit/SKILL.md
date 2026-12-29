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

Format: `<JIRA-ID> <type>(<scope>): <description>`, with the Jira ID taken from the current branch name.

- **On `main`/`master`:** do not commit. Ask for a Jira ID, then create and switch to a `<JIRA-ID>-<feature-description>` branch without asking for approval, and commit there.
- **Branch name has no Jira ID:** ask for one before drafting.
- **Jira ID in the arguments:** use it wherever this section says to ask for one. It is not the scope.

## Process

1. **Stage.** If nothing is staged, run `git add -u`, then list the files it staged and any untracked files it left out. If there are only untracked files, show `git status` and ask what to stage.
2. **Draft** the message from `git diff --staged`. A single-word argument is the scope; any other argument is the description. Either way, apply the full format.
3. **Commit** immediately. Do not ask for approval of the message.
