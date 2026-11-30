---
url: /ja/mod/gl/repo-member.md
---
# x gl repo member

リポジトリのメンバー管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gl repo member ls](#x-gl-repo-member-ls) | リポジトリのメンバーを一覧表示する |
| [x gl repo member info](#x-gl-repo-member-info) | リポジトリメンバーのユーザー情報を表示する |
| [x gl repo member add](#x-gl-repo-member-add) | リポジトリにメンバーを追加する |
| [x gl repo member edit](#x-gl-repo-member-edit) | リポジトリのメンバーを更新する |
| [x gl repo member rm](#x-gl-repo-member-rm) | リポジトリからメンバーを削除する |


### x gl repo member ls

リポジトリのメンバーを一覧表示する


- **使用方法**:

```sh
x gl repo member|collaborator ls [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--query` | 特定のユーザーを検索する |
| `--skip_users` | 指定された ID を持つユーザーを絞り込む |
| `--show_seat_info` | ユーザーのシート情報を表示する |
| `--page` | 対象ページ |
| `--per_page` | ページあたりのデータ数 |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo member info

リポジトリメンバーのユーザー情報を表示する


- **使用方法**:

```sh
x gl repo member|collaborator info [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;user_path&gt; または .id=&lt;user_id&gt; |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo member add

リポジトリにメンバーを追加する


- **使用例**:

ユーザー &lt;user_path&gt; を開発者（アクセスレベル 30）として &lt;owner/repo&gt; リポジトリに追加する

```sh
x gl repo member add --repo <owner/repo> --access_level developer <user_path>
```

- **使用方法**:

```sh
x gl repo member|collaborator add [OPTIONS] [FLAGS] <#1> <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;user_path&gt; または .id=&lt;user_id&gt; |
| `#n` |  |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--access_level` &lt;Number,guest,reporter,developer,maintainer,owner&gt; |  | 有効なアクセスレベル |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--expires_at` | YEAR-MONTH-DAY 形式の日付文字列 |
| `--invite_source` | メンバー作成処理を開始する招待の送信元 |
| `--tasks_to_be_done` | 招待されたユーザーが集中すべきタスク |
| `--tasks_repo_id` | タスクイシューを作成するプロジェクトの ID |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo member edit

リポジトリのメンバーを更新する


- **使用方法**:

```sh
x gl repo member|collaborator edit|ed [OPTIONS] [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;user_path&gt; または .id=&lt;user_id&gt; |


- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--access_level` &lt;Number,guest,reporter,developer,maintainer,owner&gt; |  | 有効なアクセスレベル |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--expires_at` | YEAR-MONTH-DAY 形式の日付文字列 |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo member rm

リポジトリからメンバーを削除する


- **使用方法**:

```sh
x gl repo member|collaborator rm [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;user_path&gt; または .id=&lt;user_id&gt; |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--unassign_issuables` | 割り当て可能な項目を未割り当てにする |
| `--yes`, `-y` | 削除確認プロンプトを無視する |
