---
name: create-pr
description: Create a pull request from the current branch with proper commit messages, PR descriptions, and Claude Code best practices. Use when the user asks to "create a PR", "open a pull request", "push and create PR", or is ready to submit their changes.
allowed-tools: Bash(git status:*), Bash(git diff:*), Bash(git log:*), Bash(git branch:*), Bash(git remote:*), Bash(git add:*), Bash(git commit:*), Bash(git push:*), Bash(gh pr create:*), Bash(gh pr view:*), Read, Agent
---

# Create PR

Create a pull request from the current branch following Claude Code best practices for commits, branches, and PR descriptions.

## Pre-flight Checks

1. **Verify git state.** Run the following commands to understand the current state:
   ```bash
   git status
   git branch --show-current
   git remote -v
   git diff HEAD --stat
   git log --oneline -5
   ```

2. **Check prerequisites:**
   - Is `gh` CLI available and authenticated? (`gh auth status 2>&1 | head -3`)
   - Is there an upstream remote? (`git remote -v`)
   - Are there uncommitted changes? (`git diff --stat`)
   - Is there an existing branch for these changes?

## Agent: Claude Code Best Practices

Before crafting commit messages and PR descriptions, launch the **claude-code-guide** agent to get guidance on Claude Code conventions:

```
Agent({
  description: "Claude Code PR best practices",
  prompt: "What are the current best practices for: (1) conventional commit message format in Claude Code projects, (2) pull request title and description conventions, (3) branch naming conventions. Report concise bullet points with examples. Under 300 words."
})
```

Use the agent's guidance to inform the commit message format and PR description structure.

## Workflow

### Step 1: Ensure a Branch Exists

If on `main` (or `master`), create a branch:

```bash
# Use conventional branch naming: type/description
# e.g., feat/add-login, fix/header-alignment, refactor/auth-module
git checkout -b <type>/<kebab-case-description>
```

Common types: `feat`, `fix`, `refactor`, `chore`, `docs`, `test`, `ci`, `perf`

### Step 2: Stage and Commit

```bash
git add -A
git commit -m "<type>(<scope>): <description>"
```

**Commit message rules:**
- Use conventional commits: `type(scope): description`
- Type: feat|fix|refactor|chore|docs|test|ci|perf
- Scope: optional, the module/area affected
- Description: imperative mood, lowercase, no period
- If there are multiple unrelated changes, ask the user or split into separate commits
- Group related changes into a single commit

### Step 3: Push the Branch

```bash
git push -u origin HEAD
```

### Step 4: Create the Pull Request

Gather PR context:
```bash
# Base branch
git merge-base HEAD $(git branch --show-current | grep -q '^main$\|^master$' && echo 'origin/main' || echo 'origin/$(git branch --show-current)')

# Full diff
git diff origin/$(git branch --show-current | sed 's/^\(.*\)\/.*/\1/' 2>/dev/null || echo 'main')..HEAD

# Recent commits
git log --oneline origin/$(git branch --show-current | sed 's/^\(.*\)\/.*/\1/' 2>/dev/null || echo 'main')..HEAD
```

Create the PR using `gh`:
```bash
gh pr create \
  --title "<type>(<scope>): <description>" \
  --body <(cat <<'PRBODY'
## Summary
<Bullet-point summary of what this PR does>

## Changes
- <Change 1>
- <Change 2>
- <Change 3>

## Testing
- <How the changes were tested>

## Checklist
- [ ] Tests added for new functionality
- [ ] No regressions in existing behavior
- [ ] Documentation updated (if applicable)
PRBODY
  )
```

**PR description rules:**
- Title matches the conventional commit format
- Summary: 1-3 bullet points explaining the purpose
- Changes: specific files/modules touched and what changed
- Testing: how to verify the changes work
- Checklist: adapt to project conventions

### Step 5: Report

Print the PR URL to the user.

## Notes

- If `gh` is not authenticated, report the issue and stop
- If there are no changes, report "nothing to commit" and stop
- If the branch already has an open PR, mention it and offer to update
- Always use the claude-code-guide agent for up-to-date conventions before writing commit messages and PR descriptions
- Respect the project's existing conventions if CLAUDE.md exists in the repo
