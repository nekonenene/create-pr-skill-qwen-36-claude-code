# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository

This is a practice repository for creating and experimenting with Claude Code skills. It currently contains no application code.

## Configuration

- **Local settings**: `.claude/settings.json` — uses a local Ollama-compatible server (`http://localhost:1234`) with model `qwen3.6-35b-a3b-ud-mlx`
- **Permissions**: `.claude/settings.local.json` — pre-approves Go-related commands (`go mod`, `go build`, `go test`, `go fmt`, `go vet`, `go get`)
- **Plans directory**: `./plans` — configured as the plans directory in settings

## Skills

Custom skills are stored in `.claude/skills/`. Currently includes:
- `create-pr` — creates a GitHub PR via `gh pr create` with conventional commit-style titles
