---
url: /ja/mod/fjo/repo.md
---
# x fjo repo

リポジトリ管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x fjo repo ls](#x-fjo-repo-ls) | 対話式で所有者のリポジトリを表示 |
| [x fjo repo ll](#x-fjo-repo-ll) | 対話式で所有者のリポジトリを表示 |
| [x fjo repo info](#x-fjo-repo-info) | リポジトリの情報を表示 |
| [x fjo repo cl](#x-fjo-repo-cl) | リポジトリをクローン |
| [x fjo repo create](#x-fjo-repo-create) | リポジトリを作成 |
| [x fjo repo edit](#x-fjo-repo-edit) | リポジトリ設定を編集 |
| [x fjo repo tag](#x-fjo-repo-tag) | リポジトリのタグ一覧を表示 |
| [x fjo repo team](#x-fjo-repo-team) | リポジトリのチーム管理 |
| [x fjo repo rm](#x-fjo-repo-rm) | リポジトリを削除 |
| [x fjo repo collaborator](#x-fjo-repo-collaborator) | リポジトリの共同作業者管理 |
| [x fjo repo branch](#x-fjo-repo-branch) | リポジトリのブランチ管理 |
| [x fjo repo pr](#x-fjo-repo-pr) | リポジトリのプルリクエスト管理 |
| [x fjo repo hook](#x-fjo-repo-hook) | リポジトリのWebhook管理 |
| [x fjo repo release](#x-fjo-repo-release) | リポジトリのリリース管理 |


### x fjo repo ls

対話式で所有者のリポジトリを表示



`x fjo repo ls` は以下のコマンドをまとめたマルチコマンドです。便捷的に使用できます
* `x fjo user repo ls`
* `x fjo org repo ls`



より細かいオプションが必要な場合は、それらのコマンドを使用してください


- **使用例**:

現在のユーザーのリポジトリを一覧で出力

```sh
x fjo repo ls
```

対話型 UI を使って組織のリポジトリを一覧表示

```sh
x fjo repo ls <org_path>
```

- **使用方法**:

```sh
x fjo repo ls
```

### x fjo repo ll

対話式で所有者のリポジトリを表示


- **使用方法**:

```sh
x fjo repo ll
```

### x fjo repo info

リポジトリの情報を表示


- **使用方法**:

```sh
x fjo repo info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;所有者のパス&gt;/&lt;リポジトリのパス&gt; |


### x fjo repo cl

リポジトリをクローン


- **使用方法**:

```sh
x fjo repo cl|clone <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;owner&gt;/&lt;repo&gt; |


### x fjo repo create

リポジトリを作成



`x fjo repo create` は次のコマンドをまとめて便捷的に使用する
* `x fjo user repo create`
* `x fjo org repo create`

より細かいオプションが必要な場合やスクリプトで使用する場合は、それらのコマンドを使用してください


- **使用例**:

x-cmd という名前の公開リポジトリを作成

```sh
x fjo repo create --access public x-cmd
```

- **使用方法**:

```sh
x fjo repo create <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x fjo repo edit

リポジトリ設定を編集


- **使用例**:

x-cmd リポジトリをプライベートリポジトリに変更

```sh
x fjo repo edit --access private user/x-cmd
```

リポジトリ "x-cmd" の名前を "myrepo" に変更

```sh
x fjo repo edit --name myrepo user/x-cmd
```

- **使用方法**:

```sh
x fjo repo edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;所有者パス&gt;/&lt;リポジトリパス&gt; |


### x fjo repo tag

リポジトリのタグ一覧を表示


- **使用方法**:

```sh
x fjo repo tag
```

### x fjo repo team

リポジトリのチーム管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x fjo repo team ls](#x-fjo-repo-team-ls) | リポジトリのチーム一覧を表示 |
| [x fjo repo team add](#x-fjo-repo-team-add) | リポジトリにチームを追加 |
| [x fjo repo team rm](#x-fjo-repo-team-rm) | リポジトリからチームを削除 |


### x fjo repo team ls

リポジトリのチーム一覧を表示


- **使用方法**:

```sh
x fjo repo team ls
```

### x fjo repo team add

リポジトリにチームを追加


- **使用例**:

リポジトリ &lt;repo&gt; にチームを追加

```sh
x fjo repo team add --repo <owner/repo> --team <team_name>
```

- **使用方法**:

```sh
x fjo repo team add
```

### x fjo repo team rm

リポジトリからチームを削除


- **使用例**:

既存の &lt;repo&gt; リポジトリをチームに追加

```sh
x fjo repo team rm --repo <owner/repo> --team <team_name>
```

- **使用方法**:

```sh
x fjo repo team rm
```

### x fjo repo rm

リポジトリを削除


- **使用方法**:

```sh
x fjo repo rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;所有者のパス&gt;/&lt;リポジトリのパス&gt; |


### x fjo repo collaborator

リポジトリの共同作業者管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x fjo repo collaborator ls](#x-fjo-repo-collaborator-ls) | 対話式でリポジトリの共同作業者を表示 |
| [x fjo repo collaborator ll](#x-fjo-repo-collaborator-ll) | ターミナルテーブルでリポジトリの共同作業者を表示 |
| [x fjo repo collaborator add](#x-fjo-repo-collaborator-add) | リポジトリに共同作業者を追加 |
| [x fjo repo collaborator edit](#x-fjo-repo-collaborator-edit) | リポジトリの共同作業者のロールを編集 |
| [x fjo repo collaborator rm](#x-fjo-repo-collaborator-rm) | リポジトリから共同作業者を削除 |


### x fjo repo collaborator ls

対話式でリポジトリの共同作業者を表示


- **使用例**:

対話型 UI で &lt;owner&gt;/&lt;repo&gt; リポジトリの共同作業者を一覧表示

```sh
x fjo repo collaborator ls --repo <owner>/<repo>
```

- **使用方法**:

```sh
x fjo repo collaborator|c ls [FLAGS]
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


### x fjo repo collaborator ll

ターミナルテーブルでリポジトリの共同作業者を表示


- **使用例**:

ターミナルテーブルで &lt;owner&gt;/&lt;repo&gt; リポジトリの共同作業者を一覧表示

```sh
x fjo repo collaborator ll --repo <owner>/<repo>
```

- **使用方法**:

```sh
x fjo repo collaborator|c ll [FLAGS]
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


### x fjo repo collaborator add

リポジトリに共同作業者を追加


- **使用例**:

共同作業者 &lt;user&gt; を &lt;org&gt;/&lt;repo&gt; に追加します。権限は push です

```sh
x fjo repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **使用方法**:

```sh
x fjo repo collaborator|c add <#1> <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーログインパス |
| `#n` |  |


### x fjo repo collaborator edit

リポジトリの共同作業者のロールを編集


- **使用方法**:

```sh
x fjo repo collaborator|c edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーログインパス |


### x fjo repo collaborator rm

リポジトリから共同作業者を削除


- **使用方法**:

```sh
x fjo repo collaborator|c rm <#1> <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーログインパス |
| `#n` |  |


### x fjo repo branch

リポジトリのブランチ管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x fjo repo branch ls](#x-fjo-repo-branch-ls) | 対話式でリポジトリのブランチを表示 |
| [x fjo repo branch ll](#x-fjo-repo-branch-ll) | ターミナルテーブルでリポジトリのブランチを表示 |
| [x fjo repo branch info](#x-fjo-repo-branch-info) | ブランチの詳細情報を表示 |
| [x fjo repo branch create](#x-fjo-repo-branch-create) | リポジトリのブランチを作成 |
| [x fjo repo branch default](#x-fjo-repo-branch-default) | リポジトリのデフォルトブランチを設定 |


### x fjo repo branch ls

対話式でリポジトリのブランチを表示


- **使用例**:

対話型 UI を使用して x-cmd/x-cmd リポジトリのすべてのブランチを一覧表示

```sh
x fjo repo branch ls -r x-cmd/x-cmd
```

- **使用方法**:

```sh
x fjo repo branch ls
```

### x fjo repo branch ll

ターミナルテーブルでリポジトリのブランチを表示


- **使用例**:

ターミナルテーブルを使用して x-cmd/x-cmd リポジトリのすべてのブランチを一覧表示

```sh
x fjo repo branch ll -r x-cmd/x-cmd
```

- **使用方法**:

```sh
x fjo repo branch ll
```

### x fjo repo branch info

ブランチの詳細情報を表示


- **使用例**:

x-cmd/x-cmd リポジトリの main ブランチの詳細を一覧表示

```sh
x fjo repo branch info --repo x-cmd/x-cmd main
```

- **使用方法**:

```sh
x fjo repo branch info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ブランチ名 |


### x fjo repo branch create

リポジトリのブランチを作成


- **使用方法**:

```sh
x fjo repo branch create
```

### x fjo repo branch default

リポジトリのデフォルトブランチを設定


- **使用方法**:

```sh
x fjo repo branch default <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ブランチ名 |


### x fjo repo pr

リポジトリのプルリクエスト管理


- **使用例**:

状態がオープンなプルリクエストを一覧表示

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

x-cmd/x-cmd リポジトリにタイトル "The bug is fixed" のプルリクエストを作成

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x fjo repo pr ls](#x-fjo-repo-pr-ls) | プルリクエストを一覧表示 |
| [x fjo repo pr create](#x-fjo-repo-pr-create) | プルリクエストを作成 |
| [x fjo repo pr edit](#x-fjo-repo-pr-edit) | プルリクエストを編集 |
| [x fjo repo pr info](#x-fjo-repo-pr-info) | プルリクエストの情報を表示 |
| [x fjo repo pr merge](#x-fjo-repo-pr-merge) | プルリクエストをマージ |
| [x fjo repo pr view](#x-fjo-repo-pr-view) | ブラウザでプルリクエストを開く |


### x fjo repo pr ls

プルリクエストを一覧表示


- **使用例**:

ステータスが「オープン」のプルリクエストを一覧表示

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **使用方法**:

```sh
x fjo repo pr ls [OPTIONS] [FLAGS]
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


### x fjo repo pr create

プルリクエストを作成


- **使用例**:

x-cmd/x-cmd リポジトリにタイトル "The bug is fixed" のプルリクエストを作成しました

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **使用方法**:

```sh
x fjo repo pr create [FLAGS]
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


### x fjo repo pr edit

プルリクエストを編集


- **使用方法**:

```sh
x fjo repo pr edit|ed [OPTIONS] [FLAGS] <#1>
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


### x fjo repo pr info

プルリクエストの情報を表示


- **使用方法**:

```sh
x fjo repo pr info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


### x fjo repo pr merge

プルリクエストをマージ


- **使用例**:

&lt;owner/repo&gt; の &lt;pr_number&gt; 番のプルリクエストをスクイッシュマージ

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **使用方法**:

```sh
x fjo repo pr merge [OPTIONS] [FLAGS] <#1>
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


### x fjo repo pr view

ブラウザでプルリクエストを開く


- **使用方法**:

```sh
x fjo repo pr view <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


### x fjo repo hook

リポジトリのWebhook管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x fjo repo hook ls](#x-fjo-repo-hook-ls) | リポジトリの webhook を一覧表示する |
| [x fjo repo hook create](#x-fjo-repo-hook-create) | リポジトリの webhook を作成する |
| [x fjo repo hook edit](#x-fjo-repo-hook-edit) | リポジトリの webhook の設定を変更する |
| [x fjo repo hook info](#x-fjo-repo-hook-info) | リポジトリの webhook の詳細情報を表示する |
| [x fjo repo hook rm](#x-fjo-repo-hook-rm) | リポジトリの webhook を削除する |


### x fjo repo hook ls

リポジトリの webhook を一覧表示する


- **使用方法**:

```sh
x fjo repo hook ls
```

### x fjo repo hook create

リポジトリの webhook を作成する


- **使用方法**:

```sh
x fjo repo hook create [OPTIONS] [FLAGS]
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


### x fjo repo hook edit

リポジトリの webhook の設定を変更する


- **使用方法**:

```sh
x fjo repo hook edit|ed [OPTIONS] [FLAGS] <#1>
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


### x fjo repo hook info

リポジトリの webhook の詳細情報を表示する


- **使用方法**:

```sh
x fjo repo hook info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Webhook ID |


### x fjo repo hook rm

リポジトリの webhook を削除する


- **使用方法**:

```sh
x fjo repo hook rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Webhook ID |


### x fjo repo release

リポジトリのリリース管理


- **使用例**:

x-cmd のすべてのリリースバージョンを一覧表示

```sh
x fjo repo release ls -r x-cmd/x-cmd
```

x-cmd/x-cmd リポジトリで v0.0.1 タグのリリースを作成

```sh
x fjo repo release create --repo x-cmd/x-cmd --tag v0.0.1
```

&lt;file_path&gt; ファイルを &lt;owner/repo&gt; リポジトリの &lt;releaese_id&gt; リリースの添付としてアップロード

```sh
x fjo repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x fjo repo release ls](#x-fjo-repo-release-ls) | リポジトリのリリースを一覧表示 |
| [x fjo repo release create](#x-fjo-repo-release-create) | リポジトリのリリースを作成 |
| [x fjo repo release rm](#x-fjo-repo-release-rm) | リポジトリのリリースを削除 |
| [x fjo repo release edit](#x-fjo-repo-release-edit) | リリース情報を更新 |
| [x fjo repo release info](#x-fjo-repo-release-info) | リポジトリの詳細情報を表示 |
| [x fjo repo release latest](#x-fjo-repo-release-latest) | 最新リリースを表示 |
| [x fjo repo release attachment](#x-fjo-repo-release-attachment) | リポジトリのリリース添付ファイル管理 |


### x fjo repo release ls

リポジトリのリリースを一覧表示


- **使用例**:

x-cmd のすべての公開バージョンを一覧表示

```sh
x fjo repo release ls -r x-cmd/x-cmd
```

- **使用方法**:

```sh
x fjo repo release ls
```

### x fjo repo release create

リポジトリのリリースを作成


- **使用例**:

v0.0.1 タグのリリースを作成

```sh
x fjo repo release create -r x-cmd/x-cmd --tag v0.0.1
```

x-cmd/x-cmd の main ブランチに、名前 v1.1.0、説明 '# v1.1.0' のリリースを作成

```sh
x fjo repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **使用方法**:

```sh
x fjo repo release create [FLAGS]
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


### x fjo repo release rm

リポジトリのリリースを削除


- **使用例**:

x-cmd/x-cmd リポジトリ内の ID &lt;release_id&gt; のリリースを削除

```sh
x fjo repo release rm -r x-cmd/x-cmd <release_id>
```

- **使用方法**:

```sh
x fjo repo release rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リリース ID |


### x fjo repo release edit

リリース情報を更新


- **使用例**:

ID &lt;release_id&gt; のリリースをプレリリース版として編集

```sh
x fjo repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **使用方法**:

```sh
x fjo repo release edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リリース ID |


### x fjo repo release info

リポジトリの詳細情報を表示


- **使用例**:

x-cmd/x-cmd リポジトリ内の ID &lt;release_id&gt; のリリース情報を表示

```sh
x fjo repo release info -r x-cmd/x-cmd <release_id>
```

- **使用方法**:

```sh
x fjo repo release info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リリース ID |


### x fjo repo release latest

最新リリースを表示


- **使用例**:

x-cmd/x-cmd の最新リリースを表示

```sh
x fjo repo release latest -r x-cmd/x-cmd
```

- **使用方法**:

```sh
x fjo repo release latest
```

### x fjo repo release attachment

リポジトリのリリース添付ファイル管理


- **使用例**:

&lt;owner/repo&gt; リポジトリ内の ID &lt;releaese_id&gt; のリリースに含まれるすべての添付リソースを一覧表示

```sh
x fjo repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

ファイル &lt;file_path&gt; を &lt;owner/repo&gt; リポジトリの &lt;releaese_id&gt; リリースの添付ファイルとしてアップロード

```sh
x fjo repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

&lt;owner/repo&gt; リポジトリ内の ID &lt;release_id&gt; のリリースからすべての添付ファイルをダウンロード

```sh
x fjo repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x fjo repo release attachment ls](#x-fjo-repo-release-attachment-ls) | リポジトリのリリース添付ファイルを一覧表示 |
| [x fjo repo release attachment info](#x-fjo-repo-release-attachment-info) | リポジトリのリリース添付ファイルの情報を取得 |
| [x fjo repo release attachment upload](#x-fjo-repo-release-attachment-upload) | リポジトリのリリース添付ファイルをアップロード |
| [x fjo repo release attachment edit](#x-fjo-repo-release-attachment-edit) | リポジトリのリリース添付ファイルの情報を編集 |
| [x fjo repo release attachment rm](#x-fjo-repo-release-attachment-rm) | リポジトリのリリース添付ファイルを削除 |
| [x fjo repo release attachment download](#x-fjo-repo-release-attachment-download) | 指定したリポジトリの添付リソースをダウンロード |
| [x fjo repo release attachment downloadall](#x-fjo-repo-release-attachment-downloadall) | 指定したリリースのすべての添付リソースをダウンロード |


### x fjo repo release attachment ls

リポジトリのリリース添付ファイルを一覧表示


- **使用例**:

&lt;owner/repo&gt; リポジトリ内の ID &lt;releaese_id&gt; のリリースに含まれるすべての添付リソースを一覧表示

```sh
x fjo repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

- **使用方法**:

```sh
x fjo repo release attachment|asset ls
```

### x fjo repo release attachment info

リポジトリのリリース添付ファイルの情報を取得


- **使用例**:

&lt;owner/repo&gt; リポジトリ内の ID &lt;attachment_id&gt; の添付リソースの情報を表示

```sh
x fjo repo release attachment info --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **使用方法**:

```sh
x fjo repo release attachment|asset info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 添付ファイル ID |


### x fjo repo release attachment upload

リポジトリのリリース添付ファイルをアップロード


- **使用例**:

ファイル &lt;file_path&gt; を &lt;owner/repo&gt; リポジトリの &lt;releaese_id&gt; リリースの添付ファイルとしてアップロード

```sh
x fjo repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **使用方法**:

```sh
x fjo repo release attachment|asset upload <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アップロードする添付ファイルのパス、stdin '-' |


### x fjo repo release attachment edit

リポジトリのリリース添付ファイルの情報を編集


- **使用例**:

&lt;owner/repo&gt; リポジトリ内の添付ファイルの名前を変更

```sh
x fjo repo release attachment edit --repo <owner/repo> --release_id <releaese_id> --name <file_name> <attachment_id>
```

- **使用方法**:

```sh
x fjo repo release attachment|asset edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 添付 ID |


### x fjo repo release attachment rm

リポジトリのリリース添付ファイルを削除


- **使用例**:

&lt;owner/repo&gt; リポジトリ内の ID &lt;attachment_id&gt; の添付リソースを削除

```sh
x fjo repo release attachment rm --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **使用方法**:

```sh
x fjo repo release attachment|asset rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 添付ファイル ID |


### x fjo repo release attachment download

指定したリポジトリの添付リソースをダウンロード


- **使用例**:

&lt;owner/repo&gt; リポジトリ内の ID &lt;attachment_id&gt; の添付リソースをダウンロード

```sh
x fjo repo release attachment download --repo <owner/repo> --release_id <releaese_id> <attachment_id>
```

- **使用方法**:

```sh
x fjo repo release attachment|asset download <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 添付ファイル ID |


### x fjo repo release attachment downloadall

指定したリリースのすべての添付リソースをダウンロード


- **使用例**:

&lt;owner/repo&gt; リポジトリ内の ID &lt;release_id&gt; のリリースからすべての添付ファイルをダウンロード

```sh
x fjo repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **使用方法**:

```sh
x fjo repo release attachment|asset downloadall <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リリース ID |
