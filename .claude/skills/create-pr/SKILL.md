---
name: create-pr
description: GitHubの `gh` CLI を用いてプルリクエストを作成する。ユーザーが「PRを作成して」「プルリクエストを開いて」「マージリクエストを作成して」「レビューに出して」「この変更をPRにして」「XのPRを開いて」などと依頼したときに使用。「レビュー準備できた」「PR開いて」「機能完成した」「レビューに出したい」といった表現でもトリガーする。GitHub を明示していない場合でも、変更を作ってレビューやマージを望んでいる場合はトリガーする。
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

# PR 作成

GitHub の `gh` CLI ツールを用いてプルリクエストを作成する。git 状態の確認から PR のタイトル・本文の生成、提出までの一連のワークフローを処理する。

## ワークフロー

### 1. git 状態の確認

現在の状態を把握するため次のコマンドを実行する：

```bash
git branch --show-current
git log --oneline @{upstream}..HEAD 2>/dev/null || git log --oneline -10
git status --short
```

確認すべきポイント：
- **現在のブランチ名** — HEAD が detached ならユーザーに通知し、ブランチ作成を提案
- **含むコミット** — リストしてユーザーに確認、またはすでに push 済みならそのまま使用
- **未コミットの変更** — 存在する場合は先にコミットするかどうかユーザーに確認
- **upstream 追跡** — ブランチが既に push されているか確認

### 2. ベースブランチの決定

次の優先順位で対象ブランチを決定する：
1. ユーザー指定のベースブランチ（プロンプトから）
2. リモートのデフォルト（`git remote show origin` または `git config --get branch.{current}.merge` で確認）
3. 一般的なデフォルト：`main`、次に `master`

自動的に決定できない場合はユーザーに確認する。

### 3. ブランチのプッシュ（必要時）

ブランチがリモートにまだ push されていない場合：

```bash
git push -u origin @{push-current}
```

リモートがまだ存在しない場合はまず作成：

```bash
git push -u origin @{push-current} --force-with-lease
```

### 4. PR タイトルと本文の生成

**タイトル** — 1行、簡潔に、conventional commit フォロー：
- フォーマット：`<type>: <summary>`（例：`feat(auth): OAuthログインを追加`）
- 複数のコミットがある場合は最も重要なものをタイトルに
- 72文字以内に抑える

**本文** — コミットメッセージから生成：

```markdown
## 概要
<このPRの目的を1文で>

## 変更内容
- <コミット1の内容>
- <コミット2の内容>
- ...

## テスト方法
<テスト方法を記載、または「自動テストでカバーされています」>
```

リポジトリに PR テンプレート（`.github/PULL_REQUEST_TEMPLATE.md`）がある場合は、その構造に従う。

### 5. プルリクエストの作成

```bash
gh pr create \
  --base <ベースブランチ> \
  --title "<タイトル>" \
  --body "<本文>"
```

ユーザーが reviewer や label を指定している場合：

```bash
gh pr create \
  --base <ベースブランチ> \
  --title "<タイトル>" \
  --body "<本文>" \
  --reviewer <ユーザー> \
  --label <ラベル>
```

### 6. 結果の報告

PR URL と簡単なサマリーを出力する。例：

> プルリクエストを作成しました: https://github.com/<owner>/<repo>/pull/<number>

## エッジケース

- **ブランチにコミットなし**: ベースに対して新しいコミットがない場合、force-create するかコミットが必要かユーザーに確認
- **PR が既に存在**: `gh pr list --head @{push-current}` で確認。存在する場合はユーザーに通知し、更新するか確認
- **マージ競合**: `gh pr create` が競合で失敗した場合、ユーザーに通知し、rebase またはマージを提案
- **gh CLI 未設置**: `gh` がインストールされていない或未認証の場合、ユーザーに通知し手動手順を提供
- **Detached HEAD**: detached HEAD 状態からは PR を作成できないことを通知。まずブランチ作成を提案

## Tips

- PR のタイトル・本文を作成する前にユーザーに確認し、プレビューを見せる
- ユーザーが特定の PR フォーマットを好む場合はそれに従う
- 小さな fixup コミットがある場合は、PR 作成前に relevant なコミットに squash することを提案（まずユーザーに確認）
