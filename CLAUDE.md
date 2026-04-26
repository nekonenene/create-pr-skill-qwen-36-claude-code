# CLAUDE.md

このファイルは、このリポジトリでコードを操作する際に Claude Code (claude.ai/code) へのガイダンスを提供します。

## リポジトリの目的

このリポジトリは、GitHub への自動プルリクエスト作成用の Claude Code スキルを含みます。

## 構造

```
.claude/
├── settings.json          # 権限許可リスト
└── skills/
    └── create-pr/
        └── SKILL.md       # PR 作成スキルの定義
```

## スキルのアーキテクチャ

スキルは Claude Code のスキル形式に従います：YAML フロントマター（name, description, allowed-tools）とマークダウン指示からなる `SKILL.md` ファイルです。このスキルは `gh` CLI を通じて GitHub PR を作成するワークフローを Claude にガイドします。

## よく使う操作

- **スキルの編集**: `.claude/skills/create-pr/SKILL.md` を修正
- **構文検証**: PyYAML をインストール（`pip install pyyaml`）後、クイックバリデータ `~/.claude/plugins/marketplaces/claude-plugins-official/plugins/skill-creator/skills/skill-creator/scripts/quick_validate.py` を実行
- **スキルのパッケージ化**: skill-creator プラグインディレクトリから `python -m scripts.package_skill <スキルパス>` を実行して `.skill` 配布ファイルを生成

## Git ルール

- コミットメッセージは日本語で書いてください
