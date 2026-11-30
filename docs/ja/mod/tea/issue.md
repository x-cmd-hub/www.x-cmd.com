---
url: /ja/mod/tea/issue.md
---
# x tea issue

リポジトリの issue 管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x tea issue ls](#x-tea-issue-ls) | リポジトリの issue を一覧する |
| [x tea issue create](#x-tea-issue-create) | issue を作成する |
| [x tea issue edit](#x-tea-issue-edit) | issue を編集する |
| [x tea issue close](#x-tea-issue-close) | issue をクローズする |
| [x tea issue reopen](#x-tea-issue-reopen) | issue を再オープンする |


### x tea issue ls

リポジトリの issue を一覧する


- **使用例**:

x-cmd/x-cmd リポジトリでラベルが bug のクローズ済み issue を表示する

```sh
x tea issue ls --labels bug --state closed -r x-cmd/x-cmd
```

- **使用方法**:

```sh
x tea issue ls
```

### x tea issue create

issue を作成する


- **使用例**:

ollama/ollama リポジトリにタイトル "A new bug"、内容 "it is a new bug" の issue を作成する

```sh
x tea issue create -r ollama/ollama --title "A new bug" --body "it is a new bug"
```

- **使用方法**:

```sh
x tea issue create
```

### x tea issue edit

issue を編集する


- **使用方法**:

```sh
x tea issue edit|ed [OPTIONS] [FLAGS] <#1>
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


### x tea issue close

issue をクローズする


- **使用例**:

ID 20 の issue をクローズする。

```sh
x tea issue close -r x-cmd/x-cmd 20
```

- **使用方法**:

```sh
x tea issue close <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Issue を識別する番号 |


### x tea issue reopen

issue を再オープンする


- **使用例**:

x-cmd/x-cmd リポジトリの ID 20 の issue を再オープンする

```sh
x tea issue reopen -r x-cmd/x-cmd 20
```

- **使用方法**:

```sh
x tea issue reopen <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Issue を識別する番号 |
