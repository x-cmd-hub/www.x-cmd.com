---
url: /ja/mod/gl/repo-hook.md
---
# x gl repo hook

リポジトリのフック管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gl repo hook ls](#x-gl-repo-hook-ls) | リポジトリのフックを一覧表示する |
| [x gl repo hook info](#x-gl-repo-hook-info) | リポジトリのフック情報を出力する |
| [x gl repo hook create](#x-gl-repo-hook-create) | リポジトリのフックを作成する |
| [x gl repo hook edit](#x-gl-repo-hook-edit) | リポジトリのフックを編集する |
| [x gl repo hook rm](#x-gl-repo-hook-rm) | リポジトリのフックを削除する |


### x gl repo hook ls

リポジトリのフックを一覧表示する


- **使用方法**:

```sh
x gl repo hook ls [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo hook info

リポジトリのフック情報を出力する


- **使用例**:

&lt;owner/repo&gt; リポジトリ内の ID 16533 のフック情報を取得する

```sh
x gl repo hook info --repo <owner/repo> 16533
```

- **使用方法**:

```sh
x gl repo hook info [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | フックの一意な識別子 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo hook create

リポジトリのフックを作成する


- **使用例**:

&lt;owner/repo&gt; リポジトリに URL &lt;url&gt; を持つフックを追加する

```sh
x gl repo hook create --repo <owner/repo> --url <url>
```

- **使用方法**:

```sh
x gl repo hook create [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--url` | フックの URL |
| `--token` | 受信したペイロードを検証するためのシークレットトークン |
| `--push_events_branch_filter` | 一致するブランチの push イベントでのみフックを実行する |
| `--issues_events` | イシューイベントでフックを実行する |
| `--job_events` | ジョブイベントでフックを実行する |
| `--note_events` | ノートイベントでフックを実行する |
| `--push_events` | push イベントでフックを実行する |
| `--pipeline_events` | パイプラインイベントでフックを実行する |
| `--tag_push_events` | タグ push イベントでフックを実行する |
| `--wiki_page_events` | Wiki イベントでフックを実行する |
| `--deployment_events` | Wiki イベントでフックを実行する |
| `--merge_requests_events` | Wiki イベントでフックを実行する |
| `--enable_ssl_verification` | フック実行時に SSL 検証を行う |
| `--confidential_note_events` | 非公開ノートのイベントでフックを実行する |
| `--confidential_issues_events` | 非公開イシューのイベントでフックを実行する |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo hook edit

リポジトリのフックを編集する


- **使用例**:

&lt;owner/repo&gt; リポジトリ内の ID 16533 のフックの URL を編集する

```sh
x gl repo hook edit --repo <owner/repo> --url <url> 16533
```

- **使用方法**:

```sh
x gl repo hook edit|ed [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | フックの一意な識別子 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--url` | フックの URL |
| `--token` | 受信したペイロードを検証するためのシークレットトークン |
| `--push_events_branch_filter` | 一致するブランチの push イベントでのみフックを実行する |
| `--issues_events` | イシューイベントでフックを実行する |
| `--job_events` | ジョブイベントでフックを実行する |
| `--note_events` | ノートイベントでフックを実行する |
| `--push_events` | push イベントでフックを実行する |
| `--pipeline_events` | パイプラインイベントでフックを実行する |
| `--releases_events` | リリースイベントでフックを実行する |
| `--tag_push_events` | タグ push イベントでフックを実行する |
| `--wiki_events` | Wiki イベントでフックを実行する |
| `--deployment_events` | Wiki イベントでフックを実行する |
| `--merge_requests_events` | Wiki イベントでフックを実行する |
| `--enable_ssl_verification` | フック実行時に SSL 検証を行う |
| `--confidential_note_events` | 非公開ノートのイベントでフックを実行する |
| `--confidential_issues_events` | 非公開イシューのイベントでフックを実行する |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo hook rm

リポジトリのフックを削除する


- **使用例**:

&lt;owner/repo&gt; リポジトリ内の ID 16533 のマージリクエストを削除する

```sh
x gl repo hook rm --repo <owner/repo> 16533
```

- **使用方法**:

```sh
x gl repo hook rm [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | フックの一意な識別子 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--yes`, `-y` | 削除確認プロンプトを無視する |
