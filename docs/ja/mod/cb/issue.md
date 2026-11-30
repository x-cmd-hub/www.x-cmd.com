---
url: /ja/mod/cb/issue.md
---
# x cb issue

リポジトリの Issue 管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x cb issue ls](#x-cb-issue-ls) | リポジトリの issue を一覧する |
| [x cb issue create](#x-cb-issue-create) | issue を作成する |
| [x cb issue edit](#x-cb-issue-edit) | issue を編集する |
| [x cb issue close](#x-cb-issue-close) | issue をクローズする |
| [x cb issue reopen](#x-cb-issue-reopen) | issue を再オープンする |


### x cb issue ls

リポジトリの issue を一覧する


- **使用例**:

x-cmd/x-cmd リポジトリで "bug" ラベルの閉じられた issue を表示する

```sh
x cb issue ls --labels bug --state closed -r x-cmd/x-cmd
```

- **使用方法**:

```sh
x cb issue ls
```

### x cb issue create

issue を作成する


- **使用例**:

ollama/ollama リポジトリにタイトル "A new bug"、内容 "it is a new bug" の issue を作成する

```sh
x cb issue create -r ollama/ollama --title "A new bug" --body "it is a new bug"
```

- **使用方法**:

```sh
x cb issue create
```

### x cb issue edit

issue を編集する


- **使用方法**:

```sh
x cb issue edit|ed [OPTIONS] [FLAGS] <#1>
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


### x cb issue close

issue をクローズする


- **使用例**:

ID 20 の issue をクローズする。

```sh
x cb issue close -r x-cmd/x-cmd 20
```

- **使用方法**:

```sh
x cb issue close <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Issue を識別する番号 |


### x cb issue reopen

issue を再オープンする


- **使用例**:

x-cmd/x-cmd リポジトリで ID 20 の issue を再オープンする

```sh
x cb issue reopen -r x-cmd/x-cmd 20
```

- **使用方法**:

```sh
x cb issue reopen <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Issue を識別する番号 |
