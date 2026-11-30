---
url: /ja/mod/gt/repo-hook.md
---
# x gt repo hook

リポジトリの webhook 管理

## 使用例

リポジトリ &lt;owner/repo&gt; のデフォルト push webhook を設定

```sh
x gt repo hook create --repo <owner/repo> --url <remote url>
```

リポジトリ &lt;owner/repo&gt; のイシュー webhook のみを設定

```sh
x gt repo hook create --repo <owner/repo> --url <remote url> --no_push_events --issues_events
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gt repo hook ls](#x-gt-repo-hook-ls) | リポジトリの webhook を一覧表示 |
| [x gt repo hook create](#x-gt-repo-hook-create) | リポジトリの webhook を作成 |
| [x gt repo hook info](#x-gt-repo-hook-info) | リポジトリの webhook の詳細情報を表示 |
| [x gt repo hook edit](#x-gt-repo-hook-edit) | リポジトリの webhook 設定を変更 |
| [x gt repo hook rm](#x-gt-repo-hook-rm) | リポジトリの webhook を削除 |
| [x gt repo hook test](#x-gt-repo-hook-test) | リポジトリの webhook URL の接続をテスト |


### x gt repo hook ls

リポジトリの webhook を一覧表示


- **使用方法**:

```sh
x gt repo hook ls [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--page` &lt;num&gt; | 対象ページ |
| `--per_page` &lt;num&gt; | 1 ページあたりのデータ数 |
| `--json`, `-j` | 生の JSON データを出力 |
| `--csv` | csv データを出力 |
| `--yml` | yml データを出力 |


### x gt repo hook create

リポジトリの webhook を作成


- **使用例**:

リポジトリ &lt;owner/repo&gt; のデフォルト push webhook を設定

```sh
x gt repo hook create --repo <owner/repo> --url <remote url>
```

リポジトリ &lt;owner/repo&gt; のイシュー webhook のみを設定

```sh
x gt repo hook create --repo <owner/repo> --url <remote url> --no_push_events --issues_events
```

- **使用方法**:

```sh
x gt repo hook create [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--url` &lt;url&gt; | リモートの HTTP URL |
| `--encryption_type` &lt;password,signkey&gt; | 暗号化方式 |
| `--password` &lt;password&gt; | 悪意あるリクエストを防ぐため、パスワード付きの URL を要求する |
| `--no_push_events` | コード push イベントを無効化（デフォルトはコード push イベント） |
| `--tag_push_events` | タグ push イベントを有効化 |
| `--issues_events` | イシューの作成/クローズイベントを有効化 |
| `--note_events` | コード/イシューのコメントイベントを有効化 |
| `--merge_requests_events` | マージリクエスト/統合イベントを有効化 |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo hook info

リポジトリの webhook の詳細情報を表示


- **使用方法**:

```sh
x gt repo hook info [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Webhook の ID（`x gt repo hook ls` で取得） |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo hook edit

リポジトリの webhook 設定を変更


- **使用方法**:

```sh
x gt repo hook edit|ed [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Webhook の ID（`x gt repo hook ls` で取得） |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--url` &lt;url&gt; | リモートの HTTP URL |
| `--encryption_type` &lt;password,signkey&gt; | 暗号化方式 |
| `--password` &lt;password&gt; | 悪意あるリクエストを防ぐため、パスワード付きの URL を要求する |
| `--no_push_events` | コード push イベントを無効化（デフォルトはコード push イベント） |
| `--tag_push_events` | タグ push イベントを有効化 |
| `--issues_events` | イシューの作成/クローズイベントを有効化 |
| `--note_events` | コード/イシューのコメントイベントを有効化 |
| `--merge_requests_events` | マージリクエスト/統合イベントを有効化 |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo hook rm

リポジトリの webhook を削除


- **使用方法**:

```sh
x gt repo hook rm [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Webhook の ID（`x gt repo hook ls` で取得） |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--yes`, `-y` | 削除確認の警告を無視する |


### x gt repo hook test

リポジトリの webhook URL の接続をテスト


- **使用方法**:

```sh
x gt repo hook test [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Webhook の ID（`x gt repo hook ls` で取得） |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
