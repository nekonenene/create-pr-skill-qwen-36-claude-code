# Pull Request Description Guide

## Title Format

```
type(scope): description
```

Examples:
- `feat(auth): add OAuth2 login flow`
- `fix(api): handle null response in user endpoint`
- `refactor(db): migrate from psycopg2 to asyncpg`

## Body Structure

### Summary
One or two sentences explaining the "what" and "why" of the PR.

### Changes
Bulleted list of specific changes. Each bullet should be one line.

```markdown
## Changes
- Added OAuth2 authorization code flow to login page
- Created `/api/auth/callback` endpoint for token exchange
- Added `useAuth` hook for session management
- Updated `.env` template with OAuth client ID/secret placeholders
```

### Testing
How to verify the changes. Be specific.

```markdown
## Testing
- Tested login flow with Google and GitHub providers
- Verified session persists across page refresh
- Checked error handling for invalid tokens
```

### Screenshots (if UI changes)
Include before/after screenshots for visual changes.

### Breaking Changes
List any breaking changes with migration notes.

```markdown
## Breaking Changes
- `getUser()` now returns `null` instead of throwing for missing users
  Migration: add null checks where `getUser()` was called without try/catch
```

## What to Avoid

- Don't write "WIP" or "draft" as the final PR — use draft PR feature in GitHub
- Don't put implementation details in the summary — save those for the Changes section
- Don't forget to mention manual testing steps
- Don't create too many small PRs — batch related changes
- Don't ignore the checklist — adapt it to your project's needs
