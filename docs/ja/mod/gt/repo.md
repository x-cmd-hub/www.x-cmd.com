---
url: /ja/mod/gt/repo.md
---
# x gt repo

リポジトリ管理

## 使用例

現在のユーザーのリポジトリをリスト形式で出力

```sh
x gt repo ll
```

現在のユーザーのリポジトリを対話式 UI で表示

```sh
x gt repo ls
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gt repo ls](#x-gt-repo-ls) | 所有者ごとのリポジトリを対話式 UI で表示 |
| [x gt repo browse](#x-gt-repo-browse) | リポジトリをウェブブラウザで開く |
| [x gt repo ll](#x-gt-repo-ll) | リポジトリを一覧表示 |
| [x gt repo create](#x-gt-repo-create) | リポジトリを作成 |
| [x gt repo edit](#x-gt-repo-edit) | リポジトリ設定を変更 |
| [x gt repo rename](#x-gt-repo-rename) | リポジトリを改名する |
| [x gt repo info](#x-gt-repo-info) | リポジトリの詳細情報を表示 |
| [x gt repo rm](#x-gt-repo-rm) | リポジトリを削除 |
| [x gt repo clear](#x-gt-repo-clear) | リポジトリを空にする |
| [x gt repo cl](#x-gt-repo-cl) | Gitee からリポジトリを clone する |
| [x gt repo fork](#x-gt-repo-fork) | Gitee からリポジトリを fork する |
| [x gt repo apply](#x-gt-repo-apply) | 宣言的設定でリポジトリを管理 |
| [x gt repo collaborator](/ja/mod/gt/repo-collaborator.md) | リポジトリのメンバー管理 |
| [x gt repo pr](/ja/mod/gt/repo-pr.md) | リポジトリのプルリクエスト管理 |
| [x gt repo issue](/ja/mod/gt/repo-issue.md) | リポジトリのイシュー管理 |
| [x gt repo tag](/ja/mod/gt/repo-tag.md) | リポジトリのタグ管理 |
| [x gt repo push](/ja/mod/gt/repo-push.md) | リポジトリの push ルール管理 |
| [x gt repo hook](/ja/mod/gt/repo-hook.md) | リポジトリの webhook 管理 |
| [x gt repo page](/ja/mod/gt/repo-page.md) | リポジトリの Pages 管理 |
| [x gt repo commit](/ja/mod/gt/repo-commit.md) | リポジトリのコミット管理 |
| [x gt repo branch](/ja/mod/gt/repo-branch.md) | リポジトリのブランチ管理 |
| [x gt repo release](/ja/mod/gt/repo-release.md) | リポジトリのリリース管理 |


### x gt repo ls

所有者ごとのリポジトリを対話式 UI で表示



`x gt repo ls` は，方便のためにまとめた複数コマンドの糖衣構文です
* `x gt user repo ls`
* `x gt org repo ls`
* `x gt enterprise repo ls`



より細かい操作が必要な場合は，これらのコマンドを直接使用してください


- **使用例**:

現在のユーザーのリポジトリを対話式 UI で表示

```sh
x gt repo ls
```

&lt;org_path&gt; のリポジトリを対話式 UI で表示

```sh
x gt repo ls <org_path>
```

- **使用方法**:

```sh
x gt repo ls [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt;（デフォルトの ownerPath : 現在のユーザー） |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--page` &lt;num&gt; | 対象ページ |
| `--per_page` &lt;num&gt; | 1 ページあたりのデータ数 |


### x gt repo browse

リポジトリをウェブブラウザで開く



::: tip 環境変数 `BROWSER` を指定すると，開く際にブラウザを使用できます
`BROWSER = "open -a '/Applications/Google Chrome.app'"`
:::


- **使用方法**:

```sh
x gt repo browse|b <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gt repo ll

所有者ごとのリポジトリを一覧表示



`x gt repo ls` は，方便のためにまとめた複数コマンドの糖衣構文です
* `x gt user repo ls`
* `x gt org repo ls`
* `x gt enterprise repo ls`

より細かい操作が必要な場合や，スクリプトで使用する場合は，これらのコマンドを直接使用してください


- **使用例**:

現在のユーザーのリポジトリをリスト形式で出力

```sh
x gt repo ls
```

&lt;org_path&gt; のリポジトリをリスト形式で出力

```sh
x gt repo ls <org_path>
```

- **使用方法**:

```sh
x gt repo ll [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt;（デフォルトの ownerPath : 現在のユーザー） |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--page` &lt;num&gt; | 対象ページ |
| `--per_page` &lt;num&gt; | 1 ページあたりのデータ数 |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo create

リポジトリを作成



`x gt repo create` は，方便のためにまとめた複数コマンドの糖衣構文です
* `x gt user repo create`
* `x gt org repo create`
* `x gt enterprise repo create`

より細かい操作が必要な場合や，スクリプトで使用する場合は，これらのコマンドを直接使用してください


- **使用例**:

現在のユーザー向けに &lt;repo_name&gt; という名前のリポジトリを作成

```sh
x gt repo create <repo_name>
```

&lt;org_path&gt; 組織向けに &lt;repo_name&gt; という名前のリポジトリを作成

```sh
x gt repo create <org_path>/<repo_name>
```

- **使用方法**:

```sh
x gt repo create [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--access` &lt;private,public&gt; | リポジトリのアクセス権 |
| `-p`, `--path` &lt;path&gt; | リポジトリのパス |
| `--description` &lt;desc&gt; | リポジトリの説明 |
| `--homepage` &lt;url&gt; | リポジトリのホームページ |
| `--gitignore_template` &lt;template_name&gt; | Git Ignore テンプレート |
| `--license_template` &lt;license_name&gt; | ライセンステンプレート |
| `--no_issue` | リポジトリのイシューを禁止 |
| `--no_wiki` | リポジトリのウィキを禁止 |
| `--no_comment` | リポジトリのコメントを禁止 |
| `--auto_init` | README でリポジトリを初期化する |


### x gt repo edit

リポジトリ設定を変更


- **使用例**:

x-cmd リポジトリをプライベートリポジトリに変更する

```sh
x gt repo edit --access private user/x-cmd
```

リポジトリ「x-cmd」を「myrepo」に改名する

```sh
x gt repo edit --name myrepo user/x-cmd
```

x-cmd リポジトリのデフォルトブランチを 'main' に変更し、イシューの作成を無効にする

```sh
x gt repo edit --default_branch main --no_issues user/x-cmd
```

- **使用方法**:

```sh
x gt repo edit|ed [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--name` &lt;rename&gt; | リポジトリの名前を変更 |
| `--access` &lt;private,public&gt; | リポジトリへのアクセス |
| `-p`, `--path` &lt;path&gt; | リポジトリのパス |
| `--description` &lt;desc&gt; | リポジトリの説明 |
| `--homepage` &lt;url&gt; | リポジトリのホームページ |
| `--default_branch` &lt;branch_name&gt; | リポジトリのデフォルトブランチ |
| `--default_merge_method` &lt;way&gt; | リポジトリのデフォルトのPRマージ方式 |
| `--no_issue` | リポジトリの issue を禁止する |
| `--no_wiki` | リポジトリの Wiki を禁止する |
| `--no_comment` | リポジトリへのコメントを禁止する |
| `--no_security_hole` | リポジトリの issue への公開アクセスを禁止する |
| `--no_pull_requests` | リポジトリのプルリクエストを禁止する |
| `--no_online_edit` | リポジトリのオンライン編集を禁止する |
| `--no_lightweight_pr` | リポジトリの軽量プルリクエストを禁止する |
| `--yes`, `-y` | コマンドラインでの非公開アクセス変更時の確認を省略する |
| `--json`, `-j` | 生の JSON データを出力する |


### x gt repo rename

リポジトリを改名する


- **使用方法**:

```sh
x gt repo rename [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リポジトリの改名 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | 生の JSON データを出力 |
| `--yes`, `-y` | 改名確認の警告を無視する |


### x gt repo info

リポジトリの詳細情報を表示


- **使用方法**:

```sh
x gt repo info [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo rm

リポジトリを削除


- **使用方法**:

```sh
x gt repo rm [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--yes`, `-y` | 削除確認の警告を無視する |


### x gt repo clear

リポジトリを空にする


- **使用方法**:

```sh
x gt repo clear [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--yes`, `-y` | 削除確認の警告を無視する |


### x gt repo cl

Gitee からリポジトリを clone する


- **使用方法**:

```sh
x gt repo cl|clone <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `#2` | ディレクトリ |


### x gt repo fork

Gitee からリポジトリを fork する


- **使用例**:

リポジトリ &lt;owner/repo&gt; を現在のユーザーのリポジトリに fork する

```sh
x gt repo fork <owner/repo>
```

- **使用方法**:

```sh
x gt repo fork [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 対象リポジトリ &lt;ownerPath&gt;/&lt;RepoPath&gt; |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--org` &lt;org_path&gt; | 組織に fork する |
| `-p`, `--path` &lt;path&gt; | fork 後のリポジトリパス（デフォルトは元リポジトリのパス） |
| `--name` &lt;name&gt; | fork 後のリポジトリ名（デフォルトは元リポジトリの名前） |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo apply

宣言的設定でリポジトリを管理


- **使用例**:

repo.yml を使って宣言的設定でリポジトリを管理

```sh
x gt repo apply ./repo.yml
```

repo.yml を使って宣言的設定でリポジトリを管理し，設定内のユーザー 'bot' にエイリアス 'x-cmd-bot' を付与

```sh
x gt repo apply ./repo.yml bot=x-cmd-bot
```

標準入力の宣言的設定データでリポジトリを管理

```sh
cat ./repo.yml | x gt repo apply -
```

- **使用方法**:

```sh
x gt repo apply <#1> <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 宣言ファイルのパス (yml, json)、stdin '-' |
| `#n` | エイリアス名リスト |
