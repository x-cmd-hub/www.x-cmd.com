---
url: /ja/mod/fjo/pr.md
---
# x fjo pr

リポジトリのプルリクエスト管理

## 使用例

状態がオープンなプルリクエストを一覧表示

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

タイトル "The bug is fixed" で x-cmd/x-cmd リポジトリにプルリクエストを作成

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x fjo pr ls](#x-fjo-pr-ls) | プルリクエストを一覧表示 |
| [x fjo pr create](#x-fjo-pr-create) | プルリクエストを作成 |
| [x fjo pr edit](#x-fjo-pr-edit) | プルリクエストを編集 |
| [x fjo pr info](#x-fjo-pr-info) | プルリクエストの情報を表示 |
| [x fjo pr merge](#x-fjo-pr-merge) | プルリクエストをマージ |
| [x fjo pr view](#x-fjo-pr-view) | ブラウザでプルリクエストを開く |


### x fjo pr ls

プルリクエストを一覧表示


- **使用例**:

ステータスが「オープン」のプルリクエストを一覧表示

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **使用方法**:

```sh
x fjo pr ls [OPTIONS] [FLAGS]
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


### x fjo pr create

プルリクエストを作成


- **使用例**:

x-cmd/x-cmd リポジトリにタイトル "The bug is fixed" のプルリクエストを作成しました

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **使用方法**:

```sh
x fjo pr create [FLAGS]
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


### x fjo pr edit

プルリクエストを編集


- **使用方法**:

```sh
x fjo pr edit|ed [OPTIONS] [FLAGS] <#1>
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


### x fjo pr info

プルリクエストの情報を表示


- **使用方法**:

```sh
x fjo pr info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


### x fjo pr merge

プルリクエストをマージ


- **使用例**:

&lt;owner/repo&gt; の &lt;pr_number&gt; 番のプルリクエストをスクイッシュマージ

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **使用方法**:

```sh
x fjo pr merge [OPTIONS] [FLAGS] <#1>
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


### x fjo pr view

ブラウザでプルリクエストを開く


- **使用方法**:

```sh
x fjo pr view <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |
