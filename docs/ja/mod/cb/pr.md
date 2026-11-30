---
url: /ja/mod/cb/pr.md
---
# x cb pr

リポジトリのプルリクエスト管理

## 使用例

状態がオープンなプルリクエストを一覧表示する

```sh
x cb repo pr ls --state open --repo <owner/repo>
```

x-cmd/x-cmd リポジトリにタイトル "The bug is fixed" のプルリクエストを作成する

```sh
x cb repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x cb pr ls](#x-cb-pr-ls) | pull request を一覧表示する |
| [x cb pr create](#x-cb-pr-create) | pull request を作成する |
| [x cb pr edit](#x-cb-pr-edit) | pull request を編集する |
| [x cb pr info](#x-cb-pr-info) | pull request の情報を表示する |
| [x cb pr merge](#x-cb-pr-merge) | pull request をマージする |
| [x cb pr view](#x-cb-pr-view) | ブラウザで pull request を開く |


### x cb pr ls

pull request を一覧表示する


- **使用例**:

状態が open の pull request を一覧表示する

```sh
x cb repo pr ls --state open --repo <owner/repo>
```

- **使用方法**:

```sh
x cb pr ls [OPTIONS] [FLAGS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | 状態でプルリクエストを絞り込む |
| `--sort` &lt;way&gt; |  | プルリクエストの並べ替え |
| `--labels` &lt;labels&gt; |  | issue ラベル |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所有者のパス&gt;/&lt;リポジトリのパス&gt; |
| `--milestone` &lt;id&gt; | マイルストーン番号 |
| `--page` &lt;num&gt; | 対象ページ |
| `--limit` &lt;num&gt; | 1ページあたりのデータ数 |
| `--json`, `-j` | 生の JSON データを出力する |
| `--csv` | csv データを出力する |
| `--yml` | yml データを出力する |


### x cb pr create

pull request を作成する


- **使用例**:

x-cmd/x-cmd リポジトリにタイトル "The bug is fixed" の pull request を作成する

```sh
x cb repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **使用方法**:

```sh
x cb pr create [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所有者のパス&gt;/&lt;リポジトリのパス&gt; |
| `--title` &lt;title&gt; | プルリクエストのタイトル |
| `--head` &lt;branch&gt; | ソースブランチ |
| `--base` &lt;branch&gt; | ターゲットブランチ |
| `--body` &lt;content&gt; | プルリクエストの内容 |
| `--due_date` &lt;timestamp&gt; | 期限日 |
| `--assignee` &lt;assignee&gt; | このプルリクエストを担当するユーザー |
| `--assignees` &lt;array&gt; | このプルリクエストを担当するユーザー |
| `--milestone` &lt;id&gt; | マイルストーン番号 |
| `--labels` &lt;labels&gt; | ラベル |
| `--json`, `-j` | 生の JSON データを出力する |


### x cb pr edit

pull request を編集する


- **使用方法**:

```sh
x cb pr edit|ed [OPTIONS] [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | プルリクエストの状態 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所有者のパス&gt;/&lt;リポジトリのパス&gt; |
| `--title` &lt;title&gt; | プルリクエストのタイトル |
| `--base` &lt;branch&gt; | 対象ブランチ |
| `--body` &lt;content&gt; | プルリクエストの内容 |
| `--due_date` &lt;timestamp&gt; | 期日 |
| `--unset_due_date` | 期日を解除する |
| `--assignee` &lt;assignee&gt; | このプルリクエストを担当するユーザー |
| `--assignees` &lt;array&gt; | このプルリクエストを担当するユーザー |
| `--milestone` &lt;id&gt; | マイルストーン番号 |
| `--labels` &lt;labels&gt; | ラベル |
| `--allow_maintainer_edit` | メンテナによる編集を許可する |
| `--json`, `-j` | 生の JSON データを出力する |


### x cb pr info

pull request の情報を表示する


- **使用方法**:

```sh
x cb pr info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


### x cb pr merge

pull request をマージする


- **使用例**:

&lt;owner/repo&gt; の PR &lt;pr_number&gt; を squash merge する

```sh
x cb repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **使用方法**:

```sh
x cb pr merge [OPTIONS] [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--merge_method` &lt;merge_method&gt; |  | マージ方式 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所有者のパス&gt;/&lt;リポジトリのパス&gt; |
| `--MergeCommitID` &lt;string&gt; | マージコミットの ID |
| `--MergeMessageField` &lt;string&gt; | マージメッセージフィールド |
| `--MergeTitleField` &lt;string&gt; | マージタイトルフィールド |
| `--head_commit_id` &lt;string&gt; | ヘッドコミットの ID |
| `--force_merge` | マージを強制する |
| `--delete_branch_after_merge` | マージ後にブランチを削除する |
| `--merge_when_checks_succeed` | チェックが成功したらマージする |


### x cb pr view

ブラウザで pull request を開く


- **使用方法**:

```sh
x cb pr view <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |
