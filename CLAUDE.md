# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This repository contains a Claude Code skill for automated pull request creation on GitHub.

## Structure

```
.claude/
├── settings.json          # Permission allowlist for Go commands
├── settings.local.json    # Local preferences (model overrides, etc.)
└── skills/
    └── create-pr/
        └── SKILL.md       # PR creation skill definition
```

## Skill Architecture

Skills follow the Claude Code skill format: a `SKILL.md` file with YAML frontmatter (name, description, allowed-tools) and markdown instructions. The skill guides Claude through creating GitHub PRs via the `gh` CLI — checking git state, resolving base branches, generating titles/bodies from commit messages, and submitting the PR.

## Common Operations

- **Edit the skill**: Modify `.claude/skills/create-pr/SKILL.md`
- **Validate syntax**: Install PyYAML (`pip install pyyaml`), then run the quick validator at `~/.claude/plugins/marketplaces/claude-plugins-official/plugins/skill-creator/skills/skill-creator/scripts/quick_validate.py`
- **Package the skill**: Run `python -m scripts.package_skill <skill-path>` from the skill-creator plugin directory to produce a `.skill` distributable

## Git Workflow

- Branch naming: `create_skill_N` pattern used for iteration
- Commit messages follow conventional commits style (e.g., `feat:`, `fix:`)
