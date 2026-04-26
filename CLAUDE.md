# CLAUDE.md

このファイルは、Claude Code (claude.ai/code) 对本リポジトリでの作業时的なガイダンスを提供します。

## リポジトリの目的

これは **Claude Code skills** (`.claude/skills/`) の作成とテストのための練習用サンドボックスです。アプリケーションのソースコードは含まれておらず、スキル定義、リファレンス、設定ファイルのみが存在します。

## スキルの構造

スキルは `.claude/skills/<name>/` 以下に配置します。

- `SKILL.md` — メインのスキル定義（frontmatter で name/description/allowed-tools を指定し、その後に markdown 形式の指示を記述）
- `references/` — スキル実行時に読み込まれる任意のリファレンスドキュメント

現在登録されているスキル：**create-pr** (`.claude/skills/create-pr/`) — `gh` CLI を通じて GitHub PR を作成し、conventional commits と構造化された PR 説明に従います。

## 設定

- `.claude/settings.json` — プロジェクト設定。`localhost:1234` のローカルプロキシを指す環境変数（モデル: `qwen3.6-35b-a3b-ud-mlx`）を含む
- `.claude/settings.local.json` — ローカル上書き設定（plans ディレクトリ、モーション削減など）
- Go ツールチェーン (`go mod`, `go build`, `go test` など) 用のパーミッションは事前に設定済み

## ワークフロー

- 新しいスキル: `.claude/skills/<name>/SKILL.md` を適切な frontmatter と指示付きで作成
- スキルのテスト: ブランチを切り替えて（例: `create_skill_1`, `create_skill_2`）スキルの定義を反復
- プランは `plans/` ディレクトリに配置（設定の `plansDirectory` で指定）
