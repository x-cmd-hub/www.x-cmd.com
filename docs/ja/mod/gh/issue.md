---
url: /ja/mod/gh/issue.md
---
# x gh issue

リポジトリの issue 管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gh issue ls](#x-gh-issue-ls) | リポジトリの issue を一覧表示 |
| [x gh issue close](#x-gh-issue-close) | issue をクローズ |
| [x gh issue create](#x-gh-issue-create) | issue を作成 |
| [x gh issue edit](#x-gh-issue-edit) | issue を編集 |
| [x gh issue reopen](#x-gh-issue-reopen) | issue を再オープン |


### x gh issue ls

リポジトリの issue を一覧表示


- **使用例**:

x-cmd/x-cmd リポジトリでラベル "bug" の終了済み issue を表示

```sh
x gh issue ls --labels bug --state closed  -r x-cmd/x-cmd
```

- **使用方法**:

```sh
x gh issue ls
```

### x gh issue close

issue をクローズ


- **使用例**:

ID 20 の issue をクローズする。

```sh
x gh issue reopen -r x-cmd/x-cmd 20
```

- **使用方法**:

```sh
x gh issue close <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | issue を識別する番号 |


### x gh issue create

issue を作成


- **使用例**:

x-cmd/x-cmd リポジトリに、タイトル "A new bug"、内容 "it is a new bug"、ラベル "bug" の issue を作成した

```sh
x gh issue create -r ollama/ollama --title "A new bug" --body "it is a new bug" --labels bug
```

- **使用方法**:

```sh
x gh issue create
```

### x gh issue edit

issue を編集


- **使用方法**:

```sh
x gh issue edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | issue を識別する番号 |


### x gh issue reopen

issue を再オープン


- **使用例**:

x-cmd/x-cmd リポジトリで ID 20 の issue を再オープン

```sh
x gh issue reopen -r x-cmd/x-cmd 20
```

- **使用方法**:

```sh
x gh issue reopen <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | issue を識別する番号 |
