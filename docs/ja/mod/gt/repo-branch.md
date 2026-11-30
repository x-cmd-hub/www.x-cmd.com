---
url: /ja/mod/gt/repo-branch.md
---
# x gt repo branch

リポジトリのブランチ管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gt repo branch ls](#x-gt-repo-branch-ls) | リポジトリのブランチを一覧表示 |
| [x gt repo branch info](#x-gt-repo-branch-info) | ブランチの詳細情報を表示 |
| [x gt repo branch create](#x-gt-repo-branch-create) | リポジトリのブランチを作成 |
| [x gt repo branch default](#x-gt-repo-branch-default) | リポジトリのデフォルトブランチを設定 |
| [x gt repo branch protection](#x-gt-repo-branch-protection) | リポジトリの保護ブランチ管理 |


### x gt repo branch ls

リポジトリのブランチを一覧表示


- **使用方法**:

```sh
x gt repo branch ls [FLAGS]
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


### x gt repo branch info

ブランチの詳細情報を表示


- **使用方法**:

```sh
x gt repo branch info [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ブランチ名 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo branch create

リポジトリのブランチを作成


- **使用方法**:

```sh
x gt repo branch create [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ブランチ名 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--refs` &lt;branch&gt; | 始点となるブランチ名 |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo branch default

リポジトリのデフォルトブランチを設定


- **使用方法**:

```sh
x gt repo branch default [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ブランチ名 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo branch protection

リポジトリの保護ブランチ管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gt repo branch protection set](#x-gt-repo-branch-protection-set) | リポジトリの保護ブランチ戦略を設定 |
| [x gt repo branch protection edit](#x-gt-repo-branch-protection-edit) | リポジトリの保護ブランチ戦略を変更 |
| [x gt repo branch protection unset](#x-gt-repo-branch-protection-unset) | リポジトリの保護ブランチ戦略を削除 |


### x gt repo branch protection set

リポジトリの保護ブランチ戦略を設定


- **使用方法**:

```sh
x gt repo branch protection set [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ブランチ名 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo branch protection edit

リポジトリの保護ブランチ戦略を変更


- **使用方法**:

```sh
x gt repo branch protection edit|ed [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 対象ブランチ名またはワイルドカード |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--pusher` &lt;admin&#124;none&#124;username(separator ;)&gt; | push を許可する名前のリスト |
| `--merger` &lt;admin&#124;none&#124;username(separator ;)&gt; | マージを許可する名前のリスト |
| `--new_wildcard` &lt;wildcard&gt; | 新しいワイルドカードを更新 |


### x gt repo branch protection unset

リポジトリの保護ブランチ戦略を削除


- **使用方法**:

```sh
x gt repo branch protection unset [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 対象ブランチ名またはワイルドカード |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
