---
url: /ja/mod/gh/pr.md
---
# x gh pr

リポジトリのプルリクエスト管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gh pr ls](#x-gh-pr-ls) | プルリクエストを一覧表示する |
| [x gh pr merge](#x-gh-pr-merge) | プルリクエストをマージする |
| [x gh pr create](#x-gh-pr-create) | プルリクエストを作成する |
| [x gh pr edit](#x-gh-pr-edit) | プルリクエストを編集する |
| [x gh pr info](#x-gh-pr-info) | プルリクエストの情報を表示する |


### x gh pr ls

プルリクエストを一覧表示する


- **使用例**:

ollama/ollama リポジトリのオープン状態の PR を一覧表示する

```sh
x gh pr ls --repo ollama/ollama
```

ollama/ollama リポジトリのクローズ状態の PR を一覧表示する

```sh
x gh pr ls --state closed --repo ollama/ollama
```

- **使用方法**:

```sh
x gh pr ls
```

### x gh pr merge

プルリクエストをマージする


- **使用例**:

リポジトリ `x-cmd/x-cmd` の ID 1 のプルリクエストを squash マージする

```sh
x gh pr merge --repo x-cmd/x-cmd --merge_method squash 1
```

- **使用方法**:

```sh
x gh pr merge <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


### x gh pr create

プルリクエストを作成する


- **使用例**:

x-cmd-pkg/x-cmd-pkg リポジトリに、タイトル "fix bug"、説明 "fix a bug" で `my_branch` から `main` 宛ての新しい PR を作成する。

```sh
x gh pr create --repo x-cmd-pkg/x-cmd-pkg --title "fix bug" --base main --body "fix a bug"  --head my_branch
```

- **使用方法**:

```sh
x gh pr create
```

### x gh pr edit

プルリクエストを編集する


- **使用例**:

番号 1 のプルリクエストのタイトルを "fix bug" に変更する

```sh
x gh pr create --repo x-cmd-pkg/x-cmd-pkg --title "fix bug" 1
```

- **使用方法**:

```sh
x gh pr edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


### x gh pr info

プルリクエストの情報を表示する


- **使用例**:

ollama/ollama リポジトリの番号 1 のプルリクエストを確認する

```sh
x gh pr info --repo ollama/ollama 1
```

- **使用方法**:

```sh
x gh pr info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |
