---
url: /ja/mod/fjo/issue.md
---
# x fjo issue

リポジトリの Issue 管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x fjo issue ls](#x-fjo-issue-ls) | リポジトリの issue を一覧表示 |
| [x fjo issue create](#x-fjo-issue-create) | issue を作成する |
| [x fjo issue edit](#x-fjo-issue-edit) | issue を編集する |
| [x fjo issue close](#x-fjo-issue-close) | issue をクローズする |
| [x fjo issue reopen](#x-fjo-issue-reopen) | issue を再度開く |


### x fjo issue ls

リポジトリの issue を一覧表示


- **使用例**:

x-cmd/x-cmd リポジトリでラベル "bug" のClosedな issue を表示する

```sh
x fjo issue ls --labels bug --state closed -r x-cmd/x-cmd
```

- **使用方法**:

```sh
x fjo issue ls
```

### x fjo issue create

issue を作成する


- **使用例**:

ollama/ollama リポジトリにタイトル "A new bug"、本文 "it is a new bug" の issue を作成する

```sh
x fjo issue create -r ollama/ollama --title "A new bug" --body "it is a new bug"
```

- **使用方法**:

```sh
x fjo issue create
```

### x fjo issue edit

issue を編集する


- **使用方法**:

```sh
x fjo issue edit|ed [OPTIONS] [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | issue を識別する番号 |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | issue の状態 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所有者パス&gt;/&lt;リポジトリパス&gt; |
| `--title` &lt;string&gt; | issue のタイトル |
| `--ref` &lt;base&gt; | ベースブランチ名または .sha=&lt;ref_SHA&gt; |
| `--body` &lt;string&gt; | issue の内容 |
| `--assignees` &lt;Array&gt; | このプルリクエストを担当するユーザー |
| `--milestone` &lt;id&gt; | マイルストーン番号 |
| `--due_date` &lt;timestamp&gt; | 期限日 |
| `--unset_due_date` | 期限日を解除する |
| `--json`, `-j` | 生の JSON データを出力する |


### x fjo issue close

issue をクローズする


- **使用例**:

ID 20 の issue をクローズする。

```sh
x fjo issue close -r x-cmd/x-cmd 20
```

- **使用方法**:

```sh
x fjo issue close <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Issue を識別する番号 |


### x fjo issue reopen

issue を再度開く


- **使用例**:

x-cmd/x-cmd リポジトリで ID 20 の issue を再度開く

```sh
x fjo issue reopen -r x-cmd/x-cmd 20
```

- **使用方法**:

```sh
x fjo issue reopen <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Issue を識別する番号 |
