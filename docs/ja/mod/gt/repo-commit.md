---
url: /ja/mod/gt/repo-commit.md
---
# x gt repo commit

リポジトリのコミット管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gt repo commit ls](#x-gt-repo-commit-ls) | リポジトリのすべてのコミット情報を一覧表示 |
| [x gt repo commit info](#x-gt-repo-commit-info) | コミットの詳細情報を表示 |
| [x gt repo commit diff](#x-gt-repo-commit-diff) | コミット間の差分を表示 |


### x gt repo commit ls

リポジトリのすべてのコミット情報を一覧表示


- **使用方法**:

```sh
x gt repo commit ls [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 基準コミットの SHA またはブランチ名 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `-p`, `--path` &lt;filer_path&gt; | リポジトリのファイルパスで絞り込み |
| `--author` &lt;user&#124;email&gt; | ユーザーのメールまたはユーザー名で絞り込み |
| `--page` &lt;num&gt; | 対象ページ |
| `--per_page` &lt;num&gt; | 1 ページあたりのデータ数 |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo commit info

コミットの詳細情報を表示


- **使用方法**:

```sh
x gt repo commit info [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 基準コミットの SHA またはブランチ名 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo commit diff

コミット間の差分を表示


- **使用方法**:

```sh
x gt repo commit diff [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--base` &lt;branch&#124;commit SHA&gt; | 基準コミットの SHA またはブランチ名 |
| `--head` &lt;branch&#124;commit SHA&gt; | 対象コミットの SHA またはブランチ名 |
