# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a practice sandbox for creating and testing **Claude Code skills** (`.claude/skills/`). There is no application source code — the repository only contains skill definitions, references, and configuration.

## Skill Structure

Skills live under `.claude/skills/<name>/`:

- `SKILL.md` — The main skill definition (frontmatter with name/description/allowed-tools, plus markdown instructions)
- `references/` — Optional reference documents loaded during skill execution

Current skill: **create-pr** (`.claude/skills/create-pr/`) — creates GitHub PRs via `gh` CLI following conventional commits and structured PR descriptions.

## Settings

- `.claude/settings.json` — Project settings including env vars pointing to a local proxy at `localhost:1234` (model: `qwen3.6-35b-a3b-ud-mlx`)
- `.claude/settings.local.json` — Local overrides (plans directory, reduced motion, etc.)
- Permissions are pre-configured for Go tooling (`go mod`, `go build`, `go test`, etc.)

## Workflow

- New skills: create `.claude/skills/<name>/SKILL.md` with proper frontmatter and instructions
- Test skills: switch branches (e.g., `create_skill_1`, `create_skill_2`) to iterate on skill definitions
- Plans go in the `plans/` directory (configured via `plansDirectory` in settings)
