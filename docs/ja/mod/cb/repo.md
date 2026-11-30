---
url: /ja/mod/cb/repo.md
---
# x cb repo

リポジトリ管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x cb repo ls](#x-cb-repo-ls) | 対話型 UI で所有者のリポジトリを表示 |
| [x cb repo ll](#x-cb-repo-ll) | ターミナルテーブルで所有者のリポジトリを表示 |
| [x cb repo info](#x-cb-repo-info) | リポジトリの情報を表示 |
| [x cb repo cl](#x-cb-repo-cl) | リポジトリをクローン |
| [x cb repo create](#x-cb-repo-create) | リポジトリを作成 |
| [x cb repo edit](#x-cb-repo-edit) | リポジトリ設定を編集 |
| [x cb repo tag](#x-cb-repo-tag) | リポジトリのタグ一覧 |
| [x cb repo team](#x-cb-repo-team) | リポジトリのチーム管理 |
| [x cb repo rm](#x-cb-repo-rm) | リポジトリを削除 |
| [x cb repo collaborator](#x-cb-repo-collaborator) | リポジトリの共同作業者管理 |
| [x cb repo branch](#x-cb-repo-branch) | リポジトリのブランチ管理 |
| [x cb repo pr](#x-cb-repo-pr) | リポジトリのプルリクエスト管理 |
| [x cb repo hook](#x-cb-repo-hook) | リポジトリの Webhook 管理 |
| [x cb repo release](#x-cb-repo-release) | リポジトリのリリース管理 |


### x cb repo ls

対話型 UI で所有者のリポジトリを表示



`x cb repo ls` は複数のコマンドをまとめた複合コマンドで、便利に利用できます
* `x cb user repo ls`
* `x cb org repo ls`



より詳細なオプションが必要な場合は、それらのコマンドを使用してください


- **使用例**:

現在のユーザーのリポジトリを一覧表示

```sh
x cb repo ls
```

対話型 UI を使って組織のリポジトリを一覧表示

```sh
x cb repo ls <org_path>
```

- **使用方法**:

```sh
x cb repo ls
```

### x cb repo ll

ターミナルテーブルで所有者のリポジトリを表示


- **使用方法**:

```sh
x cb repo ll
```

### x cb repo info

リポジトリの情報を表示


- **使用方法**:

```sh
x cb repo info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;所有者のパス&gt;/&lt;リポジトリのパス&gt; |


### x cb repo cl

リポジトリをクローン


- **使用方法**:

```sh
x cb repo cl|clone <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;所有者&gt;/&lt;リポジトリ&gt; |


### x cb repo create

リポジトリを作成



`x cb repo create` は複数のコマンドをまとめた複合コマンドで、便利に利用できます
* `x cb user repo create`
* `x cb org repo create`

より詳細なオプションが必要거나スクリプトで使用する場合は、それらのコマンドを使用してください


- **使用例**:

x-cmd という名前の公開リポジトリを作成

```sh
x cb repo create --access public x-cmd
```

- **使用方法**:

```sh
x cb repo create <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x cb repo edit

リポジトリ設定を編集


- **使用例**:

x-cmd リポジトリをプライベートリポジトリに変更

```sh
x cb repo edit --access private user/x-cmd
```

リポジトリ "x-cmd" を "myrepo" にリネーム

```sh
x cb repo edit --name myrepo user/x-cmd
```

- **使用方法**:

```sh
x cb repo edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;所有者パス&gt;/&lt;リポジトリパス&gt; |


### x cb repo tag

リポジトリのタグ一覧


- **使用方法**:

```sh
x cb repo tag
```

### x cb repo team

リポジトリのチーム管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x cb repo team ls](#x-cb-repo-team-ls) | リポジトリのチーム一覧 |
| [x cb repo team add](#x-cb-repo-team-add) | リポジトリにチームを追加 |
| [x cb repo team rm](#x-cb-repo-team-rm) | リポジトリからチームを削除 |


### x cb repo team ls

リポジトリのチーム一覧


- **使用方法**:

```sh
x cb repo team ls
```

### x cb repo team add

リポジトリにチームを追加


- **使用例**:

&lt;repo&gt; リポジトリにチームを追加

```sh
x cb repo team add --repo <owner/repo> --team <team_name>
```

- **使用方法**:

```sh
x cb repo team add
```

### x cb repo team rm

リポジトリからチームを削除


- **使用例**:

既存の &lt;repo&gt; リポジトリをチームに追加

```sh
x cb repo team rm --repo <owner/repo> --team <team_name>
```

- **使用方法**:

```sh
x cb repo team rm
```

### x cb repo rm

リポジトリを削除


- **使用方法**:

```sh
x cb repo rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;所有者のパス&gt;/&lt;リポジトリのパス&gt; |


### x cb repo collaborator

リポジトリの共同作業者管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x cb repo collaborator ls](#x-cb-repo-collaborator-ls) | 対話型 UI でリポジトリの共同作業者を表示 |
| [x cb repo collaborator ll](#x-cb-repo-collaborator-ll) | ターミナルテーブルでリポジトリの共同作業者を表示 |
| [x cb repo collaborator add](#x-cb-repo-collaborator-add) | リポジトリに共同作業者を追加 |
| [x cb repo collaborator edit](#x-cb-repo-collaborator-edit) | リポジトリの共同作業者の権限を編集 |
| [x cb repo collaborator rm](#x-cb-repo-collaborator-rm) | リポジトリから共同作業者を削除 |


### x cb repo collaborator ls

対話型 UI でリポジトリの共同作業者を表示


- **使用例**:

対話型 UI で &lt;owner&gt;/&lt;repo&gt; リポジトリの共同作業者を一覧表示

```sh
x cb repo collaborator ls --repo <owner>/<repo>
```

- **使用方法**:

```sh
x cb repo collaborator|c ls [FLAGS]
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


### x cb repo collaborator ll

ターミナルテーブルでリポジトリの共同作業者を表示


- **使用例**:

ターミナルテーブルで &lt;owner&gt;/&lt;repo&gt; リポジトリの共同作業者を一覧表示

```sh
x cb repo collaborator ll --repo <owner>/<repo>
```

- **使用方法**:

```sh
x cb repo collaborator|c ll [FLAGS]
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


### x cb repo collaborator add

リポジトリに共同作業者を追加


- **使用例**:

&lt;user&gt; を &lt;org&gt;/&lt;repo&gt; の共同作業者に追加します。権限は push です

```sh
x cb repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **使用方法**:

```sh
x cb repo collaborator|c add <#1> <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーのログインパス |
| `#n` |  |


### x cb repo collaborator edit

リポジトリの共同作業者の権限を編集


- **使用方法**:

```sh
x cb repo collaborator|c edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーのログインパス |


### x cb repo collaborator rm

リポジトリから共同作業者を削除


- **使用方法**:

```sh
x cb repo collaborator|c rm <#1> <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーのログインパス |
| `#n` |  |


### x cb repo branch

リポジトリのブランチ管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x cb repo branch ls](#x-cb-repo-branch-ls) | 対話型 UI でリポジトリのブランチを表示 |
| [x cb repo branch ll](#x-cb-repo-branch-ll) | ターミナルテーブルでリポジトリのブランチを表示 |
| [x cb repo branch info](#x-cb-repo-branch-info) | ブランチの詳細情報を表示 |
| [x cb repo branch create](#x-cb-repo-branch-create) | リポジトリのブランチを作成 |
| [x cb repo branch default](#x-cb-repo-branch-default) | リポジトリの既定ブランチを設定 |


### x cb repo branch ls

対話型 UI でリポジトリのブランチを表示


- **使用例**:

対話型 UI を使用して x-cmd/x-cmd リポジトリのすべてのブランチを一覧表示

```sh
x cb repo branch ls -r x-cmd/x-cmd
```

- **使用方法**:

```sh
x cb repo branch ls
```

### x cb repo branch ll

ターミナルテーブルでリポジトリのブランチを表示


- **使用例**:

ターミナルテーブルを使用して x-cmd/x-cmd リポジトリのすべてのブランチを一覧表示

```sh
x cb repo branch ll -r x-cmd/x-cmd
```

- **使用方法**:

```sh
x cb repo branch ll
```

### x cb repo branch info

ブランチの詳細情報を表示


- **使用例**:

x-cmd/x-cmd リポジトリの main ブランチの詳細を一覧表示

```sh
x cb repo branch info --repo x-cmd/x-cmd main
```

- **使用方法**:

```sh
x cb repo branch info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ブランチ名 |


### x cb repo branch create

リポジトリのブランチを作成


- **使用方法**:

```sh
x cb repo branch create
```

### x cb repo branch default

リポジトリの既定ブランチを設定


- **使用方法**:

```sh
x cb repo branch default <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ブランチ名 |


### x cb repo pr

リポジトリのプルリクエスト管理


- **使用例**:

ステータスが open のプルリクエストを一覧表示

```sh
x cb repo pr ls --state open --repo <owner/repo>
```

"The bug is fixed" というタイトルで x-cmd/x-cmd リポジトリにプルリクエストを作成しました

```sh
x cb repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x cb repo pr ls](#x-cb-repo-pr-ls) | プルリクエストを一覧表示 |
| [x cb repo pr create](#x-cb-repo-pr-create) | プルリクエストを作成 |
| [x cb repo pr edit](#x-cb-repo-pr-edit) | プルリクエストを編集 |
| [x cb repo pr info](#x-cb-repo-pr-info) | プルリクエストの情報を表示 |
| [x cb repo pr merge](#x-cb-repo-pr-merge) | プルリクエストをマージ |
| [x cb repo pr view](#x-cb-repo-pr-view) | ブラウザでプルリクエストを開く |


### x cb repo pr ls

プルリクエストを一覧表示


- **使用例**:

ステータスが「オープン」のプルリクエストを一覧表示

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **使用方法**:

```sh
x cb repo pr ls [OPTIONS] [FLAGS]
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


### x cb repo pr create

プルリクエストを作成


- **使用例**:

x-cmd/x-cmd リポジトリにタイトル "The bug is fixed" のプルリクエストを作成しました

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **使用方法**:

```sh
x cb repo pr create [FLAGS]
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


### x cb repo pr edit

プルリクエストを編集


- **使用方法**:

```sh
x cb repo pr edit|ed [OPTIONS] [FLAGS] <#1>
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


### x cb repo pr info

プルリクエストの情報を表示


- **使用方法**:

```sh
x cb repo pr info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


### x cb repo pr merge

プルリクエストをマージ


- **使用例**:

&lt;owner/repo&gt; の &lt;pr_number&gt; 番のプルリクエストをスクイッシュマージ

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **使用方法**:

```sh
x cb repo pr merge [OPTIONS] [FLAGS] <#1>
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


### x cb repo pr view

ブラウザでプルリクエストを開く


- **使用方法**:

```sh
x cb repo pr view <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


### x cb repo hook

リポジトリの Webhook 管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x cb repo hook ls](#x-cb-repo-hook-ls) | リポジトリの Webhook を一覧表示する |
| [x cb repo hook create](#x-cb-repo-hook-create) | リポジトリの Webhook を作成する |
| [x cb repo hook edit](#x-cb-repo-hook-edit) | リポジトリの Webhook 設定を編集する |
| [x cb repo hook info](#x-cb-repo-hook-info) | リポジトリの Webhook の詳細情報を表示する |
| [x cb repo hook rm](#x-cb-repo-hook-rm) | リポジトリの Webhook を削除する |


### x cb repo hook ls

リポジトリの Webhook を一覧表示する


- **使用方法**:

```sh
x cb repo hook ls
```

### x cb repo hook create

リポジトリの Webhook を作成する


- **使用方法**:

```sh
x cb repo hook create [OPTIONS] [FLAGS]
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


### x cb repo hook edit

リポジトリの Webhook 設定を編集する


- **使用方法**:

```sh
x cb repo hook edit|ed [OPTIONS] [FLAGS] <#1>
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


### x cb repo hook info

リポジトリの Webhook の詳細情報を表示する


- **使用方法**:

```sh
x cb repo hook info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Webhook ID |


### x cb repo hook rm

リポジトリの Webhook を削除する


- **使用方法**:

```sh
x cb repo hook rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Webhook ID |


### x cb repo release

リポジトリのリリース管理


- **使用例**:

x-cmd のすべてのリリース版を一覧表示

```sh
x cb repo release ls -r x-cmd/x-cmd
```

x-cmd/x-cmd リポジトリのタグ v0.0.1 用にリリースを作成

```sh
x cb repo release create --repo x-cmd/x-cmd --tag v0.0.1
```

&lt;owner/repo&gt; リポジトリで &lt;file_path&gt; ファイルを &lt;releaese_id&gt; リリースのアタッチメントとしてアップロード

```sh
x cb repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x cb repo release ls](#x-cb-repo-release-ls) | リポジトリのリリースを一覧表示 |
| [x cb repo release create](#x-cb-repo-release-create) | リポジトリのリリースを作成 |
| [x cb repo release rm](#x-cb-repo-release-rm) | リポジトリのリリースを削除 |
| [x cb repo release edit](#x-cb-repo-release-edit) | リリース情報を更新 |
| [x cb repo release info](#x-cb-repo-release-info) | リポジトリの詳細情報を表示 |
| [x cb repo release latest](#x-cb-repo-release-latest) | 最新リリースを表示 |
| [x cb repo release attachment](#x-cb-repo-release-attachment) | リポジトリのリリース添付ファイル管理 |


### x cb repo release ls

リポジトリのリリースを一覧表示


- **使用例**:

x-cmd のすべての公開バージョンを一覧表示

```sh
x cb repo release ls -r x-cmd/x-cmd
```

- **使用方法**:

```sh
x cb repo release ls
```

### x cb repo release create

リポジトリのリリースを作成


- **使用例**:

v0.0.1 タグのリリースを作成

```sh
x cb repo release create -r x-cmd/x-cmd --tag v0.0.1
```

x-cmd/x-cmd の main ブランチに、名前 v1.1.0、説明 '# v1.1.0' のリリースを作成

```sh
x cb repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **使用方法**:

```sh
x cb repo release create [FLAGS]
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


### x cb repo release rm

リポジトリのリリースを削除


- **使用例**:

x-cmd/x-cmd リポジトリ内の ID &lt;release_id&gt; のリリースを削除

```sh
x cb repo release rm -r x-cmd/x-cmd <release_id>
```

- **使用方法**:

```sh
x cb repo release rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リリース ID |


### x cb repo release edit

リリース情報を更新


- **使用例**:

ID &lt;release_id&gt; のリリースをプレリリース版として編集

```sh
x cb repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **使用方法**:

```sh
x cb repo release edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リリース ID |


### x cb repo release info

リポジトリの詳細情報を表示


- **使用例**:

x-cmd/x-cmd リポジトリ内の ID &lt;release_id&gt; のリリース情報を表示

```sh
x cb repo release info -r x-cmd/x-cmd <release_id>
```

- **使用方法**:

```sh
x cb repo release info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リリース ID |


### x cb repo release latest

最新リリースを表示


- **使用例**:

x-cmd/x-cmd の最新リリースを表示

```sh
x cb repo release latest -r x-cmd/x-cmd
```

- **使用方法**:

```sh
x cb repo release latest
```

### x cb repo release attachment

リポジトリのリリース添付ファイル管理


- **使用例**:

&lt;owner/repo&gt; リポジトリ内の ID &lt;releaese_id&gt; のリリースに含まれるすべての添付リソースを一覧表示

```sh
x cb repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

ファイル &lt;file_path&gt; を &lt;owner/repo&gt; リポジトリの &lt;releaese_id&gt; リリースの添付ファイルとしてアップロード

```sh
x cb repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

&lt;owner/repo&gt; リポジトリ内の ID &lt;release_id&gt; のリリースからすべての添付ファイルをダウンロード

```sh
x cb repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x cb repo release attachment ls](#x-cb-repo-release-attachment-ls) | リポジトリのリリース添付ファイルを一覧表示 |
| [x cb repo release attachment info](#x-cb-repo-release-attachment-info) | リポジトリのリリース添付ファイルの情報を取得 |
| [x cb repo release attachment upload](#x-cb-repo-release-attachment-upload) | リポジトリのリリース添付ファイルをアップロード |
| [x cb repo release attachment edit](#x-cb-repo-release-attachment-edit) | リポジトリのリリース添付ファイルの情報を編集 |
| [x cb repo release attachment rm](#x-cb-repo-release-attachment-rm) | リポジトリのリリース添付ファイルを削除 |
| [x cb repo release attachment download](#x-cb-repo-release-attachment-download) | 指定したリポジトリの添付リソースをダウンロード |
| [x cb repo release attachment downloadall](#x-cb-repo-release-attachment-downloadall) | 指定したリリースのすべての添付リソースをダウンロード |


### x cb repo release attachment ls

リポジトリのリリース添付ファイルを一覧表示


- **使用例**:

&lt;owner/repo&gt; リポジトリ内の ID &lt;releaese_id&gt; のリリースに含まれるすべての添付リソースを一覧表示

```sh
x cb repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

- **使用方法**:

```sh
x cb repo release attachment|asset ls
```

### x cb repo release attachment info

リポジトリのリリース添付ファイルの情報を取得


- **使用例**:

&lt;owner/repo&gt; リポジトリ内の ID &lt;attachment_id&gt; の添付リソースの情報を表示

```sh
x cb repo release attachment info --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **使用方法**:

```sh
x cb repo release attachment|asset info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 添付ファイル ID |


### x cb repo release attachment upload

リポジトリのリリース添付ファイルをアップロード


- **使用例**:

ファイル &lt;file_path&gt; を &lt;owner/repo&gt; リポジトリの &lt;releaese_id&gt; リリースの添付ファイルとしてアップロード

```sh
x cb repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **使用方法**:

```sh
x cb repo release attachment|asset upload <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アップロードする添付ファイルのパス、stdin '-' |


### x cb repo release attachment edit

リポジトリのリリース添付ファイルの情報を編集


- **使用例**:

&lt;owner/repo&gt; リポジトリ内の添付ファイルの名前を変更

```sh
x cb repo release attachment edit --repo <owner/repo> --release_id <releaese_id> --name <file_name> <attachment_id>
```

- **使用方法**:

```sh
x cb repo release attachment|asset edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 添付 ID |


### x cb repo release attachment rm

リポジトリのリリース添付ファイルを削除


- **使用例**:

&lt;owner/repo&gt; リポジトリ内の ID &lt;attachment_id&gt; の添付リソースを削除

```sh
x cb repo release attachment rm --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **使用方法**:

```sh
x cb repo release attachment|asset rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 添付ファイル ID |


### x cb repo release attachment download

指定したリポジトリの添付リソースをダウンロード


- **使用例**:

&lt;owner/repo&gt; リポジトリ内の ID &lt;attachment_id&gt; の添付リソースをダウンロード

```sh
x cb repo release attachment download --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **使用方法**:

```sh
x cb repo release attachment|asset download <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 添付ファイル ID |


### x cb repo release attachment downloadall

指定したリリースのすべての添付リソースをダウンロード


- **使用例**:

&lt;owner/repo&gt; リポジトリ内の ID &lt;release_id&gt; のリリースからすべての添付ファイルをダウンロード

```sh
x cb repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **使用方法**:

```sh
x cb repo release attachment|asset downloadall <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リリース ID |
