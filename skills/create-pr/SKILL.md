---
name: create-pr
description: Create a pull request on GitHub using the `gh` CLI. Use this skill when the user asks to "create a PR", "open a pull request", "make a pull request", "submit a PR", "create a merge request", "push for review", "merge this", "open a PR for X", or any variation of creating or submitting a pull request. Also use when the user says "this is ready for review", "can you open a PR", "I'm done with this feature", or mentions sending changes for review. Trigger even if the user doesn't explicitly mention GitHub — if they've made changes and want them reviewed or merged, use this skill.
allowed-tools:
  - Bash(git *)
  - Bash(gh pr create *)
  - Bash(gh pr list *)
  - Bash(git remote show *)
  - Bash(git config --get *)
  - Bash(git push *)
  - Bash(git log *)
  - Bash(git branch *)
  - Bash(git status *)
---

# Create PR

Create a pull request on GitHub using the `gh` CLI tool. This skill handles the full workflow from checking git state to submitting the PR with a well-written title and description.

## Workflow

### 1. Check Git State

Run these commands to understand the current state:

```bash
git branch --show-current
git log --oneline @{upstream}..HEAD 2>/dev/null || git log --oneline -10
git status --short
```

Determine:
- **Current branch name** — if HEAD is detached, inform the user and suggest creating a branch
- **Commits to include** — list them for the user to confirm, or use if already pushed
- **Uncommitted changes** — if any exist, ask the user whether to commit them first
- **Upstream tracking** — check if the branch is already pushed

### 2. Determine Base Branch

Resolve the target branch using this priority order:
1. User-specified base branch (from the prompt)
2. Remote's default (check `git remote show origin` or `git config --get branch.{current}.merge`)
3. Common defaults: `main`, then `master`

If the base branch cannot be determined automatically, ask the user.

### 3. Push Branch (if needed)

If the branch is not yet pushed to the remote:

```bash
git push -u origin @{push-current}
```

If the remote doesn't exist yet, create it first:

```bash
git push -u origin @{push-current} --force-with-lease
```

### 4. Generate PR Title and Body

**Title** — one line, concise, following conventional commit style:
- Format: `<type>: <summary>` (e.g., `feat(auth): add OAuth2 login`)
- If there are multiple commits, use the most significant one as the title
- Keep it under 72 characters

**Body** — generate from commit messages:

```markdown
## Summary
<One sentence describing what this PR does>

## Changes
- <Bullet from commit 1>
- <Bullet from commit 2>
- ...

## Test plan
<Describe how to test, or "Automated tests cover this change">
```

If the repo has a PR template (`.github/PULL_REQUEST_TEMPLATE.md`), follow its structure.

### 5. Create the Pull Request

```bash
gh pr create \
  --base <base-branch> \
  --title "<title>" \
  --body "<body>"
```

If the user specified reviewers, labels, or other metadata:

```bash
gh pr create \
  --base <base-branch> \
  --title "<title>" \
  --body "<body>" \
  --reviewer <user> \
  --label <label>
```

### 6. Report Result

Print the PR URL and a brief summary. Example:

> Pull request created: https://github.com/<owner>/<repo>/pull/<number>

## Edge Cases

- **No commits on branch**: If the branch has no new commits vs the base, ask the user whether they want to force-create the PR or if they need to commit first.
- **PR already exists**: Check with `gh pr list --head @{push-current}`. If one exists, inform the user and offer to update it instead.
- **Merge conflicts**: If `gh pr create` fails due to conflicts, inform the user and suggest rebasing or merging the base branch.
- **No gh CLI**: If `gh` is not installed or not authenticated, inform the user and provide the manual steps.
- **Detached HEAD**: Inform the user that a PR cannot be created from a detached HEAD state. Suggest creating a branch first.

## Tips

- Always confirm with the user before creating the PR if the title/body looks off. Show a preview.
- If the user has a preferred PR format (e.g., specific sections), follow it.
- For small fixup commits, consider squashing into the relevant commit before creating the PR — ask the user first.
