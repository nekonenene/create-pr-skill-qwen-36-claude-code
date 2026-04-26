---
name: create-pr
description: Create a pull request on GitHub for the current branch. Use when the user asks to create a PR, open a pull request, or send changes for review.
disable-model-invocation: true
allowed-tools: Bash(gh *), Bash(git *)
---

# Create Pull Request

Create a pull request for the current branch using GitHub CLI.

## Steps

1. **Check prerequisites**
   - Verify GitHub CLI is authenticated: `gh auth status`
   - Identify the current branch: `git branch --show-current`
   - Identify the remote and base branch

2. **Gather context**
   - List commits on this branch since diverging from base: `git log --oneline <base>..HEAD`
   - Show a summary of changes: `git diff --stat <base>...HEAD`
   - Check if the branch is up to date with the base branch

3. **Determine base branch**
   - Try to identify the default branch (main, master, or configured default)
   - If the user specifies a base branch, use that instead

4. **Create the PR**
   - Draft a concise title and descriptive body based on the commits and changes
   - Title format: `[type]: brief description of changes`
   - Body should include: summary of changes, motivation, testing notes
   - Use appropriate labels if applicable (e.g., `bugfix`, `feature`, `docs`)
   - Create the PR: `gh pr create --base <base> --title "<title>" --body "<body>"`

5. **Report results**
   - Share the PR URL with the user
   - Confirm the PR was created successfully

## Guidelines

- **Title**: Keep it under 70 characters, use conventional commit style (e.g., `feat:`, `fix:`, `refactor:`)
- **Body**: Summarize what changed and why. Include any relevant context for reviewers.
- **Draft PR**: If changes are WIP, create as draft: add `--draft` flag
- **Labels**: Suggest relevant labels based on the type of changes
- **Reviewers**: Ask the user if they want to add specific reviewers
- **Branch**: Always delete the branch after merge is suggested as a follow-up option

## Error Handling

- If `gh auth status` fails, instruct the user to authenticate first
- If the remote is not GitHub, inform the user and suggest setting up the remote
- If the base branch cannot be determined, ask the user for clarification
