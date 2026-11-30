---
url: /ja/mod/git/pr.md
---
# x git pr

現在のリポジトリの PR 管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x git pr ls](#x-git-pr-ls) | 現在のリポジトリの PR を一覧表示する |
| [x git pr create](#x-git-pr-create) | 現在のリポジトリに新しい PR を追加する |
| [x git pr edit](#x-git-pr-edit) | 現在のリポジトリの PR を編集する |
| [x git pr merge](#x-git-pr-merge) | 現在のリポジトリの PR をマージする |
| [x git pr open](#x-git-pr-open) | 現在のリポジトリの PR ページをウェブブラウザで開く |


### x git pr ls

現在のリポジトリの PR を一覧表示する


- **使用方法**:

```sh
x git pr ls
```

### x git pr create

現在のリポジトリに新しい PR を追加する


- **使用方法**:

```sh
x git pr create
```

### x git pr edit

現在のリポジトリの PR を編集する


- **使用方法**:

```sh
x git pr edit
```

### x git pr merge

現在のリポジトリの PR をマージする


- **使用方法**:

```sh
x git pr merge <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | マージリクエスト ID |


### x git pr open

現在のリポジトリの PR ページをウェブブラウザで開く


- **使用方法**:

```sh
x git pr open
```