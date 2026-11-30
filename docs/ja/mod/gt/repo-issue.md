---
url: /ja/mod/gt/repo-issue.md
---
# x gt repo issue

リポジトリのイシュー管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gt repo issue ls](#x-gt-repo-issue-ls) | リポジトリのイシューを一覧表示 |
| [x gt repo issue info](#x-gt-repo-issue-info) | リポジトリのイシューの詳細情報を取得 |
| [x gt repo issue log](#x-gt-repo-issue-log) | リポジトリのイシューのログを一覧表示 |
| [x gt repo issue comment](#x-gt-repo-issue-comment) | イシューコメント管理 |


### x gt repo issue ls

リポジトリのイシューを一覧表示


- **使用方法**:

```sh
x gt repo issue ls [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--direction` &lt;desc,asc&gt; | 並べ替え方向 |
| `--sort` &lt;created,updated&gt; | 並べ替え方法 |
| `--state` &lt;all,...&gt; | イシューの状態 |
| `--labels` &lt;labels(separator ,)&gt; | ラベルで絞り込み |
| `--assignee` &lt;username&gt; | 担当者 |
| `--creator` &lt;username&gt; | 作成者 |
| `--program` &lt;project_name&gt; | プロジェクト名 |
| `--page` &lt;num&gt; | 対象ページ |
| `--per_page` &lt;num&gt; | 1 ページあたりのデータ数 |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo issue info

リポジトリのイシューの詳細情報を取得


- **使用方法**:

```sh
x gt repo issue info [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | イシュー番号（大文字小文字を区別し、# は付けない） |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo issue log

リポジトリのイシューのログを一覧表示


- **使用方法**:

```sh
x gt repo issue log [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | イシュー番号（大文字小文字を区別し、# は付けない） |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--sort` &lt;desc,asc&gt; | 並べ替え方向 |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo issue comment

イシューコメント管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gt repo issue comment ls](#x-gt-repo-issue-comment-ls) | すべてのコメントを一覧表示 |
| [x gt repo issue comment create](#x-gt-repo-issue-comment-create) | コメントを作成 |
| [x gt repo issue comment edit](#x-gt-repo-issue-comment-edit) | コメントを変更 |
| [x gt repo issue comment rm](#x-gt-repo-issue-comment-rm) | コメントを削除 |


### x gt repo issue comment ls

すべてのコメントを一覧表示


- **使用方法**:

```sh
x gt repo issue comment ls [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | イシュー番号（大文字小文字を区別し、# は付けない） |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--since` &lt;ISO 8601&gt; | 基準日 |
| `--order` &lt;asc,desc&gt; | 並べ替え方向 |
| `--page` &lt;num&gt; | 対象ページ |
| `--per_page` &lt;num&gt; | 1 ページあたりのデータ数 |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo issue comment create

コメントを作成


- **使用方法**:

```sh
x gt repo issue comment create [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | イシュー番号（大文字小文字を区別し、# は付けない） |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--body` &lt;body&gt; | コメントの内容 |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo issue comment edit

コメントを変更


- **使用方法**:

```sh
x gt repo issue comment edit|ed [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | イシュー番号（大文字小文字を区別し、# は付けない） |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--body` &lt;body&gt; | コメントの内容 |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo issue comment rm

コメントを削除


- **使用方法**:

```sh
x gt repo issue comment rm [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | イシュー番号（大文字小文字を区別し、# は付けない） |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
