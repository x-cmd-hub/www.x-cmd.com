---
url: /ja/mod/gl/repo-branch.md
---
# x gl repo branch

リポジトリのブランチ管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gl repo branch ls](#x-gl-repo-branch-ls) | リポジトリのブランチを一覧表示する |
| [x gl repo branch info](#x-gl-repo-branch-info) | リポジトリのブランチ情報を取得する |
| [x gl repo branch rm](#x-gl-repo-branch-rm) | リポジトリのブランチを削除する |
| [x gl repo branch default](#x-gl-repo-branch-default) | デフォルトブランチを設定する |
| [x gl repo branch protection](#x-gl-repo-branch-protection) | 保護されたブランチの管理 |


### x gl repo branch ls

リポジトリのブランチを一覧表示する


- **使用方法**:

```sh
x gl repo branch ls [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--search` &lt;owner/repo&gt; | 検索文字列を含むブランチの一覧を返す |
| `--page` | 対象ページ |
| `--per_page` | ページあたりのデータ数 |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo branch info

リポジトリのブランチ情報を取得する


- **使用方法**:

```sh
x gl repo branch info [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ブランチ名 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo branch rm

リポジトリのブランチを削除する


- **使用方法**:

```sh
x gl repo branch rm [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ブランチ名 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--merged` | リポジトリのデフォルトブランチにマージ済みのすべてのブランチを削除する |


### x gl repo branch default

デフォルトブランチを設定する


- **使用方法**:

```sh
x gl repo branch default [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ブランチ名 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo branch protection

保護されたブランチの管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gl repo branch protection info](#x-gl-repo-branch-protection-info) | 保護されたブランチの情報 |
| [x gl repo branch protection ls](#x-gl-repo-branch-protection-ls) | 保護されたブランチのリスト |
| [x gl repo branch protection unset](#x-gl-repo-branch-protection-unset) | ブランチ保護を解除する |
| [x gl repo branch protection set](#x-gl-repo-branch-protection-set) | ブランチを保護されたブランチに設定する |


### x gl repo branch protection info

保護されたブランチの情報


- **使用方法**:

```sh
x gl repo branch protection info [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ブランチ名 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo branch protection ls

保護されたブランチのリスト


- **使用方法**:

```sh
x gl repo branch protection ls [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--search` | 検索する保護されたブランチの名前または名前の一部 |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo branch protection unset

ブランチ保護を解除する


- **使用方法**:

```sh
x gl repo branch protection unset [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ブランチ名 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |


### x gl repo branch protection set

ブランチを保護されたブランチに設定する


- **使用方法**:

```sh
x gl repo branch protection set [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ブランチ名 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--push_access_level` | push に許可されるアクセスレベル (デフォルト: 40) |
| `--merge_access_level` | マージに許可されるアクセスレベル (デフォルト: 40) |
| `--unprotect_access_level` | 保護の解除に許可されるアクセスレベル (デフォルト: 40) |
| `--allow_force_push` | push 権限を持つすべてのユーザーに強制 push を許可する |
| `--json`, `-j` | 生の JSON データを出力する |
