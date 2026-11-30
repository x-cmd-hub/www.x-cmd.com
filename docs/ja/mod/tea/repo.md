---
url: /ja/mod/tea/repo.md
---
# x tea repo

リポジトリ管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x tea repo ls](#x-tea-repo-ls) | 対話型 UI で所有者別のリポジトリを表示 |
| [x tea repo ll](#x-tea-repo-ll) | ターミナルテーブルで所有者別のリポジトリを表示 |
| [x tea repo info](#x-tea-repo-info) | リポジトリの情報を表示する |
| [x tea repo cl](#x-tea-repo-cl) | リポジトリをクローンする |
| [x tea repo create](#x-tea-repo-create) | リポジトリを作成する |
| [x tea repo edit](#x-tea-repo-edit) | リポジトリの設定を変更する |
| [x tea repo tag](#x-tea-repo-tag) | リポジトリのタグ一覧を表示する |
| [x tea repo team](#x-tea-repo-team) | リポジトリのチーム一覧を表示する |
| [x tea repo rm](#x-tea-repo-rm) | リポジトリを削除する |
| [x tea repo collaborator](#x-tea-repo-collaborator) | リポジトリの共同作業者管理 |
| [x tea repo branch](#x-tea-repo-branch) | リポジトリのブランチ管理 |
| [x tea repo pr](#x-tea-repo-pr) | リポジトリのプルリクエスト管理 |
| [x tea repo hook](#x-tea-repo-hook) | リポジトリのWebhook管理 |
| [x tea repo release](#x-tea-repo-release) | リポジトリのリリース管理 |


### x tea repo ls

対話型 UI で所有者別のリポジトリを表示



`x tea repo ls` は，方便的に使うための複数コマンドのまとめ構文です
* `x tea user repo ls`
* `x tea org repo ls`



より細かなオプションが必要な場合は，それらを直接使用してください


- **使用例**:

現在のユーザーのリポジトリを一覧表示する

```sh
x tea repo ls
```

対話型 UI を使って組織のリポジトリを一覧表示する

```sh
x tea repo ls <org_path>
```

- **使用方法**:

```sh
x tea repo ls
```

### x tea repo ll

ターミナルテーブルで所有者別のリポジトリを表示


- **使用方法**:

```sh
x tea repo ll
```

### x tea repo info

リポジトリの情報を表示する


- **使用方法**:

```sh
x tea repo info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;所有者のパス&gt;/&lt;リポジトリのパス&gt; |


### x tea repo cl

リポジトリをクローンする


- **使用方法**:

```sh
x tea repo cl|clone <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;owner&gt;/&lt;repo&gt; |


### x tea repo create

リポジトリを作成する



`x tea repo create` は，方便的に使うための複数コマンドのまとめ構文です
* `x tea user repo create`
* `x tea org repo create`

より細かなオプションが必要な場合，またはスクリプトで使用する場合は，それらを直接使用してください


- **使用例**:

x-cmd という名前の公開リポジトリを作成する

```sh
x tea repo create --access public x-cmd
```

- **使用方法**:

```sh
x tea repo create <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x tea repo edit

リポジトリの設定を変更する


- **使用例**:

x-cmd リポジトリをプライベートリポジトリに変更する

```sh
x tea repo edit --access private user/x-cmd
```

リポジトリ "x-cmd" を "myrepo" に変更する

```sh
x tea repo edit --name myrepo user/x-cmd
```

- **使用方法**:

```sh
x tea repo edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;所有者パス&gt;/&lt;リポジトリパス&gt; |


### x tea repo tag

リポジトリのタグ一覧を表示する


- **使用方法**:

```sh
x tea repo tag
```

### x tea repo team

リポジトリのチーム一覧を表示する


- **使用方法**:

```sh
x tea repo team
```

### x tea repo rm

リポジトリを削除する


- **使用方法**:

```sh
x tea repo rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;所有者のパス&gt;/&lt;リポジトリのパス&gt; |


### x tea repo collaborator

リポジトリの共同作業者管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x tea repo collaborator ls](#x-tea-repo-collaborator-ls) | 対話型 UI でリポジトリの共同作業者を表示 |
| [x tea repo collaborator ll](#x-tea-repo-collaborator-ll) | ターミナルテーブルでリポジトリの共同作業者を表示 |
| [x tea repo collaborator add](#x-tea-repo-collaborator-add) | リポジトリに共同作業者を追加する |
| [x tea repo collaborator edit](#x-tea-repo-collaborator-edit) | リポジトリの共同作業者の権限を変更する |
| [x tea repo collaborator rm](#x-tea-repo-collaborator-rm) | リポジトリから共同作業者を削除する |


### x tea repo collaborator ls

対話型 UI でリポジトリの共同作業者を表示


- **使用例**:

対話型 UI でリポジトリ &lt;owner&gt;/&lt;repo&gt; の共同作業者を一覧表示する

```sh
x tea repo collaborator ls --repo <owner>/<repo>
```

- **使用方法**:

```sh
x tea repo collaborator|c ls [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | '&lt;所有者のパス&gt;/&lt;リポジトリのパス&gt;' |
| `--page` &lt;num&gt; | 対象ページ |
| `--limit` &lt;num&gt; | 1ページあたりのデータ数 |
| `--json`, `-j` | 生の JSON データを出力 |
| `--csv` | csv データを出力 |
| `--yml` | yml データを出力 |


### x tea repo collaborator ll

ターミナルテーブルでリポジトリの共同作業者を表示


- **使用例**:

ターミナルテーブルでリポジトリ &lt;owner&gt;/&lt;repo&gt; の共同作業者を一覧表示する

```sh
x tea repo collaborator ll --repo <owner>/<repo>
```

- **使用方法**:

```sh
x tea repo collaborator|c ll [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | '&lt;所有者のパス&gt;/&lt;リポジトリのパス&gt;' |
| `--page` &lt;num&gt; | 対象ページ |
| `--limit` &lt;num&gt; | 1ページあたりのデータ数 |
| `--json`, `-j` | 生の JSON データを出力 |
| `--csv` | csv データを出力 |
| `--yml` | yml データを出力 |


### x tea repo collaborator add

リポジトリに共同作業者を追加する


- **使用例**:

共同作業者 &lt;user&gt; を &lt;org&gt;/&lt;repo&gt; に追加します。権限は push です

```sh
x tea repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **使用方法**:

```sh
x tea repo collaborator|c add <#1> <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーのログインパス |
| `#n` |  |


### x tea repo collaborator edit

リポジトリの共同作業者の権限を変更する


- **使用方法**:

```sh
x tea repo collaborator|c edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーのログインパス |


### x tea repo collaborator rm

リポジトリから共同作業者を削除する


- **使用方法**:

```sh
x tea repo collaborator|c rm <#1> <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーのログインパス |
| `#n` |  |


### x tea repo branch

リポジトリのブランチ管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x tea repo branch ls](#x-tea-repo-branch-ls) | 対話型 UI でリポジトリのブランチを表示 |
| [x tea repo branch ll](#x-tea-repo-branch-ll) | ターミナルテーブルでリポジトリのブランチを表示 |
| [x tea repo branch info](#x-tea-repo-branch-info) | ブランチの詳細情報を表示する |
| [x tea repo branch create](#x-tea-repo-branch-create) | リポジトリのブランチを作成する |
| [x tea repo branch default](#x-tea-repo-branch-default) | リポジトリのデフォルトブランチを設定する |


### x tea repo branch ls

対話型 UI でリポジトリのブランチを表示


- **使用例**:

対話型 UI を使って x-cmd/x-cmd リポジトリのすべてのブランチを一覧表示する

```sh
x tea repo branch ls -r x-cmd/x-cmd
```

- **使用方法**:

```sh
x tea repo branch ls
```

### x tea repo branch ll

ターミナルテーブルでリポジトリのブランチを表示


- **使用例**:

ターミナルテーブルを使って x-cmd/x-cmd リポジトリのすべてのブランチを一覧表示する

```sh
x tea repo branch ll -r x-cmd/x-cmd
```

- **使用方法**:

```sh
x tea repo branch ll
```

### x tea repo branch info

ブランチの詳細情報を表示する


- **使用例**:

x-cmd/x-cmd リポジトリの main ブランチの詳細を一覧表示する

```sh
x tea repo branch info --repo x-cmd/x-cmd main
```

- **使用方法**:

```sh
x tea repo branch info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ブランチ名 |


### x tea repo branch create

リポジトリのブランチを作成する


- **使用方法**:

```sh
x tea repo branch create
```

### x tea repo branch default

リポジトリのデフォルトブランチを設定する


- **使用方法**:

```sh
x tea repo branch default <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ブランチ名 |


### x tea repo pr

リポジトリのプルリクエスト管理


- **使用例**:

状態がオープン（open）のプルリクエストを一覧表示する

```sh
x tea repo pr ls --state open --repo <owner/repo>
```

タイトル "The bug is fixed" で x-cmd/x-cmd リポジトリにプルリクエストを作成する

```sh
x tea repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x tea repo pr ls](#x-tea-repo-pr-ls) | プルリクエストを一覧表示 |
| [x tea repo pr create](#x-tea-repo-pr-create) | プルリクエストを作成 |
| [x tea repo pr edit](#x-tea-repo-pr-edit) | プルリクエストを編集 |
| [x tea repo pr info](#x-tea-repo-pr-info) | プルリクエストの情報を表示 |
| [x tea repo pr merge](#x-tea-repo-pr-merge) | プルリクエストをマージ |
| [x tea repo pr view](#x-tea-repo-pr-view) | ブラウザでプルリクエストを開く |


### x tea repo pr ls

プルリクエストを一覧表示


- **使用例**:

ステータスが「オープン」のプルリクエストを一覧表示

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **使用方法**:

```sh
x tea repo pr ls [OPTIONS] [FLAGS]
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


### x tea repo pr create

プルリクエストを作成


- **使用例**:

x-cmd/x-cmd リポジトリにタイトル "The bug is fixed" のプルリクエストを作成しました

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **使用方法**:

```sh
x tea repo pr create [FLAGS]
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


### x tea repo pr edit

プルリクエストを編集


- **使用方法**:

```sh
x tea repo pr edit|ed [OPTIONS] [FLAGS] <#1>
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


### x tea repo pr info

プルリクエストの情報を表示


- **使用方法**:

```sh
x tea repo pr info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


### x tea repo pr merge

プルリクエストをマージ


- **使用例**:

&lt;owner/repo&gt; の &lt;pr_number&gt; 番のプルリクエストをスクイッシュマージ

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **使用方法**:

```sh
x tea repo pr merge [OPTIONS] [FLAGS] <#1>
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


### x tea repo pr view

ブラウザでプルリクエストを開く


- **使用方法**:

```sh
x tea repo pr view <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


### x tea repo hook

リポジトリのWebhook管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x tea repo hook ls](#x-tea-repo-hook-ls) | リポジトリの webhook を一覧表示します |
| [x tea repo hook create](#x-tea-repo-hook-create) | リポジトリの webhook を作成します |
| [x tea repo hook edit](#x-tea-repo-hook-edit) | リポジトリの webhook の設定を変更します |
| [x tea repo hook info](#x-tea-repo-hook-info) | リポジトリの webhook の詳細情報を表示します |
| [x tea repo hook rm](#x-tea-repo-hook-rm) | リポジトリの webhook を削除します |


### x tea repo hook ls

リポジトリの webhook を一覧表示します


- **使用方法**:

```sh
x tea repo hook ls
```

### x tea repo hook create

リポジトリの webhook を作成します


- **使用方法**:

```sh
x tea repo hook create [OPTIONS] [FLAGS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--content_type` &lt;content_type&gt; |  | リクエストの content_type |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所有者のパス&gt;/&lt;リポジトリのパス&gt; |
| `--url` &lt;url&gt; | ペイロードの配信先 URL |
| `--type` &lt;type&gt; | Webhook の種類 |
| `--events` &lt;events(separator ,)&gt; | フックを起動するイベント |
| `--branch_filter` &lt;string&gt; | ブランチフィルタ |
| `--authorization_header` &lt;string&gt; | 認可ヘッダー |
| `--active` | Webhook が発火したときに通知を送信するかどうかを決定する |
| `--json`, `-j` | 生の JSON データを出力する |


### x tea repo hook edit

リポジトリの webhook の設定を変更します


- **使用方法**:

```sh
x tea repo hook edit|ed [OPTIONS] [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Webhook の ID |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--content_type` &lt;content_type&gt; |  | リクエストの content_type |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;所有者パス&gt;/&lt;リポジトリパス&gt; |
| `--url` &lt;url&gt; | ペイロードの配信先となる URL |
| `--events` &lt;events(separator ,)&gt; | フックが発火するイベント |
| `--branch_filter` &lt;string&gt; | ブランチフィルター |
| `--authorization_header` &lt;string&gt; | 認可ヘッダー |
| `--active` | Webhook が発火したときに通知を送信するかどうかを指定します |
| `--json`, `-j` | 生の JSON データを出力する |


### x tea repo hook info

リポジトリの webhook の詳細情報を表示します


- **使用方法**:

```sh
x tea repo hook info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Webhook ID |


### x tea repo hook rm

リポジトリの webhook を削除します


- **使用方法**:

```sh
x tea repo hook rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Webhook ID |


### x tea repo release

リポジトリのリリース管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x tea repo release ls](#x-tea-repo-release-ls) | リポジトリのリリースを一覧表示 |
| [x tea repo release create](#x-tea-repo-release-create) | リポジトリのリリースを作成 |
| [x tea repo release rm](#x-tea-repo-release-rm) | リポジトリのリリースを削除 |
| [x tea repo release edit](#x-tea-repo-release-edit) | リリース情報を更新 |
| [x tea repo release info](#x-tea-repo-release-info) | リポジトリの詳細情報を表示 |
| [x tea repo release latest](#x-tea-repo-release-latest) | 最新のリリースを表示 |
| [x tea repo release attachment](#x-tea-repo-release-attachment) | リポジトリのリリース添付ファイル管理 |


### x tea repo release ls

リポジトリのリリースを一覧表示


- **使用例**:

x-cmd/x-cmd のすべてのリリースバージョンを一覧表示

```sh
x tea repo release ls -r x-cmd/x-cmd
```

- **使用方法**:

```sh
x tea repo release ls
```

### x tea repo release create

リポジトリのリリースを作成


- **使用方法**:

```sh
x tea repo release create [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;スペースのパス&gt;/&lt;リポジトリのパス&gt; |
| `--tag` &lt;tag_name&gt; | タグ名を指定してください |
| `--name` &lt;release_name&gt; | リリース名 |
| `--body` &lt;release_desc&gt; | リリース説明 |
| `--target_commitish` &lt;target_commitish&gt; | リリースのブランチ |
| `--draft` | 下書きかどうか |
| `--prerelease` | プレリリース版かどうか |
| `--json`, `-j` | 生の JSON データを出力する |


### x tea repo release rm

リポジトリのリリースを削除


- **使用方法**:

```sh
x tea repo release rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リリース ID |


### x tea repo release edit

リリース情報を更新


- **使用方法**:

```sh
x tea repo release edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リリース ID |


### x tea repo release info

リポジトリの詳細情報を表示


- **使用方法**:

```sh
x tea repo release info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リリース ID |


### x tea repo release latest

最新のリリースを表示


- **使用方法**:

```sh
x tea repo release latest
```

### x tea repo release attachment

リポジトリのリリース添付ファイル管理


- **使用例**:

&lt;owner/repo&gt; リポジトリの &lt;releaese_id&gt; リリースの添付ファイルを一覧表示

```sh
x tea repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

&lt;file_path&gt; ファイルを &lt;owner/repo&gt; リポジトリの &lt;releaese_id&gt; リリースの添付ファイルとしてアップロード

```sh
x tea repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x tea repo release attachment ls](#x-tea-repo-release-attachment-ls) | リポジトリのリリース添付ファイルを一覧表示 |
| [x tea repo release attachment info](#x-tea-repo-release-attachment-info) | リポジトリのリリース添付ファイル情報を取得 |
| [x tea repo release attachment upload](#x-tea-repo-release-attachment-upload) | リポジトリのリリース添付ファイルをアップロード |
| [x tea repo release attachment edit](#x-tea-repo-release-attachment-edit) | リポジトリのリリース添付ファイル情報を編集 |
| [x tea repo release attachment rm](#x-tea-repo-release-attachment-rm) | リポジトリのリリース添付ファイルを削除 |
| [x tea repo release attachment download](#x-tea-repo-release-attachment-download) | 指定されたリポジトリの添付リソースをダウンロード |
| [x tea repo release attachment downloadall](#x-tea-repo-release-attachment-downloadall) | 指定されたリリースのすべての添付リソースをダウンロード |


### x tea repo release attachment ls

リポジトリのリリース添付ファイルを一覧表示


- **使用方法**:

```sh
x tea repo release attachment|asset ls
```

### x tea repo release attachment info

リポジトリのリリース添付ファイル情報を取得


- **使用方法**:

```sh
x tea repo release attachment|asset info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 添付ファイル ID |


### x tea repo release attachment upload

リポジトリのリリース添付ファイルをアップロード


- **使用方法**:

```sh
x tea repo release attachment|asset upload <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アップロードする添付ファイルのパス、stdin '-' |


### x tea repo release attachment edit

リポジトリのリリース添付ファイル情報を編集


- **使用方法**:

```sh
x tea repo release attachment|asset edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 添付 ID |


### x tea repo release attachment rm

リポジトリのリリース添付ファイルを削除


- **使用方法**:

```sh
x tea repo release attachment|asset rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 添付ファイル ID |


### x tea repo release attachment download

指定されたリポジトリの添付リソースをダウンロード


- **使用方法**:

```sh
x tea repo release attachment|asset download <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 添付ファイル ID |


### x tea repo release attachment downloadall

指定されたリリースのすべての添付リソースをダウンロード


- **使用方法**:

```sh
x tea repo release attachment|asset downloadall <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リリース ID |
