---
url: /ja/mod/gt/repo-collaborator.md
---
# x gt repo collaborator

リポジトリのメンバー管理

## 使用例

リポジトリ &lt;owner&gt;/&lt;repo&gt; のメンバーを一覧表示

```sh
x gt repo collaborator ls --repo <owner>/<repo>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gt repo collaborator ls](#x-gt-repo-collaborator-ls) | メンバーのリポジトリを対話式 UI で表示 |
| [x gt repo collaborator ll](#x-gt-repo-collaborator-ll) | リポジトリのメンバーを一覧表示 |
| [x gt repo collaborator add](#x-gt-repo-collaborator-add) | リポジトリにメンバーを追加 |
| [x gt repo collaborator edit](#x-gt-repo-collaborator-edit) | リポジトリのメンバーの権限を変更 |
| [x gt repo collaborator rm](#x-gt-repo-collaborator-rm) | リポジトリのメンバーを削除 |


### x gt repo collaborator ls

メンバーのリポジトリを対話式 UI で表示


- **使用例**:

現在のリポジトリのメンバーを対話式 UI で表示

```sh
x gt repo collaborator ls --repo <repo>
```

組織リポジトリ &lt;org_path&gt;/&lt;repo&gt; のメンバーを対話式 UI で表示

```sh
x gt repo collaborator ls --repo <org_path>/<repo>
```

- **使用方法**:

```sh
x gt repo collaborator ls [FLAGS]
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


### x gt repo collaborator ll

リポジトリのメンバーを一覧表示


- **使用例**:

現在のリポジトリのメンバーを一覧表示

```sh
x gt repo collaborator ls --repo <repo>
```

組織リポジトリ &lt;org_path&gt;/&lt;repo&gt; のメンバーを一覧表示

```sh
x gt repo collaborator ls --repo <org_path>/<repo>
```

- **使用方法**:

```sh
x gt repo collaborator ll [FLAGS]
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


### x gt repo collaborator add

リポジトリにメンバーを追加


- **使用例**:

&lt;user&gt; を &lt;org&gt;/&lt;repo&gt; のメンバーに追加し、権限を push にする

```sh
x gt repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **使用方法**:

```sh
x gt repo collaborator add [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーのログインパス |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--permission`, `-p` | メンバーの権限 |
| `--repo`, `-r` | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo collaborator edit

リポジトリのメンバーの権限を変更



::: danger
Gitee のインターフェース制限により、個人権限は変更できません
:::


- **使用例**:

&lt;org&gt;/&lt;repo&gt; のメンバー &lt;user&gt; の権限を push に変更する

```sh
x gt repo collaborator edit --repo <org>/<repo> --permission push <user>
```

- **使用方法**:

```sh
x gt repo collaborator edit|ed [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーのログインパス |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--permission`, `-p` &lt;pull,push,admin&gt; | メンバーの権限 |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo collaborator rm

リポジトリのメンバーを削除


- **使用方法**:

```sh
x gt repo collaborator rm [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーのログインパス |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--yes`, `-y` | 削除確認の警告を無視する |
