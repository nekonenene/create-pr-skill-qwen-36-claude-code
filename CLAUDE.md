# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## リポジトリについて

このリポジトリは Claude Code のスキル作成・実験用の練習リポジトリです。現在はアプリケーションコードを含んでいません。

## 設定

- **ローカル設定**: `.claude/settings.json` — ローカルの Ollama 互換サーバー (`http://localhost:1234`) を使用し、モデルは `qwen3.6-35b-a3b-ud-mlx`
- **権限**: `.claude/settings.local.json` — Go 関連コマンド (`go mod`, `go build`, `go test`, `go fmt`, `go vet`, `go get`) を事前承認
- **plans ディレクトリ**: `./plans` — 設定で plans ディレクトリとして指定済み

## スキル

カスタムスキルは `.claude/skills/` に保存されます。現在含まれるスキル:
- `create-pr` — conventional commit スタイルのタイトルで `gh pr create` により GitHub PR を作成
