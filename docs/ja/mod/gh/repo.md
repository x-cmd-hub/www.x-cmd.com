---
url: /ja/mod/gh/repo.md
---
# x gh repo

リポジトリ管理

## 使用例

現在のユーザーのリポジトリをリスト形式で出力

```sh
x gh repo ls
```

対話型 UI で現在ユーザーのリポジトリを表示

```sh
x gh repo app
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gh repo ls](#x-gh-repo-ls) | 対話型 UI で所有者別のリポジトリを表示 |
| [x gh repo ll](#x-gh-repo-ll) | 所有者ごとのリポジトリを表示する |
| [x gh repo info](#x-gh-repo-info) | リポジトリの詳細情報を表示する |
| [x gh repo create](#x-gh-repo-create) | リポジトリを作成する |
| [x gh repo edit](#x-gh-repo-edit) | リポジトリ設定を編集する |
| [x gh repo rename](#x-gh-repo-rename) | リポジトリの名前を変更する |
| [x gh repo rm](#x-gh-repo-rm) | リポジトリを削除する |
| [x gh repo browse](#x-gh-repo-browse) | リポジトリをウェブブラウザで開く |
| [x gh repo cl](#x-gh-repo-cl) | GitHub からリポジトリをクローンする |
| [x gh repo fork](#x-gh-repo-fork) | GitHub からリポジトリをフォークする |
| [x gh repo download](#x-gh-repo-download) | GitHub からリポジトリのソースアーカイブをダウンロードする |
| [x gh repo apply](#x-gh-repo-apply) | 宣言的設定でリポジトリを管理する |
| [x gh repo team](#x-gh-repo-team) | リポジトリのチームを表示する |
| [x gh repo collaborator](/ja/mod/gh/repo-collaborator.md) | リポジトリの共同作業者管理 |
| [x gh repo file](/ja/mod/gh/repo-file.md) | リポジトリの共同作業者管理 |
| [x gh repo pr](/ja/mod/gh/repo-pr.md) | リポジトリのプルリクエスト管理 |
| [x gh repo hook](/ja/mod/gh/repo-hook.md) | リポジトリの Webhook 管理 |
| [x gh repo branch](/ja/mod/gh/repo-branch.md) | リポジトリのブランチ管理 |
| [x gh repo tag](/ja/mod/gh/repo-tag.md) | リポジトリのタグ管理 |
| [x gh repo release](/ja/mod/gh/repo-release.md) | リポジトリのリリース管理 |
| [x gh repo label](/ja/mod/gh/repo-label.md) | リポジトリの Issue ラベル管理 |
| [x gh repo topic](/ja/mod/gh/repo-topic.md) | リポジトリのトピック管理 |


### x gh repo ls

対話型 UI で所有者別のリポジトリを表示



`x gh repo ls` は複数のコマンドをまとめて使うための複合コマンドです
* `x gh user repo ls`
* `x gh org repo ls`



より細かい制御が必要な場合は、こちらを使用してください


- **使用例**:

対話型 UI で現在ユーザーのリポジトリを表示

```sh
x gh repo ls
```

対話型 UI で &lt;org_path&gt; のリポジトリを表示

```sh
x gh repo ls <org_path>
```

対話型 UI で現在のすべての公開リポジトリを表示する

```sh
x gh repo ls --type public
```

対話型 UI で現在の公開リポジトリを作成日順に一覧表示する

```sh
x gh repo ls --type public --sort created
```

- **使用方法**:

```sh
x gh repo ls <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 所有者のパス |


### x gh repo ll

所有者ごとのリポジトリを表示



`x gh repo ll` は複数のコマンドをまとめて使うための複合コマンドです
* `x gh user repo ll`
* `x gh org repo ll`

より細かい制御やスクリプト内での利用が必要な場合は、こちらを使用してください


- **使用例**:

現在のユーザーのリポジトリをリスト形式で出力

```sh
x gh repo ll
```

&lt;org_path&gt; のリポジトリをリスト形式で出力

```sh
x gh repo ll <org_path>
```

ターミナルテーブルで現在のすべての公開リポジトリを表示する

```sh
x gh repo ll --type public
```

ターミナルテーブルで現在の公開リポジトリを作成日順に一覧表示する

```sh
x gh repo ll --type public --sort created
```

- **使用方法**:

```sh
x gh repo ll <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 所有者のパス |


### x gh repo info

リポジトリの詳細情報を表示する


- **使用例**:

x-cmd リポジトリの情報を表示する

```sh
x gh repo info x-cmd/x-cmd
```

- **使用方法**:

```sh
x gh repo info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo create

リポジトリを作成



`x gh repo create` は複数のコマンドをまとめて使うための複合コマンドです
* `x gh user repo create`
* `x gh org repo create`

より細かい制御やスクリプト内での利用が必要な場合は、こちらを使用してください


- **使用例**:

x-cmd という名前の公開リポジトリを作成する

```sh
x gh repo create --access public x-cmd
```

BSD-2-Clause ライセンスと説明 "it is my repo" を備えた "x-cmd" という名前の GitHub リポジトリを作成する

```sh
x gh repo create --license_template BSD-2-Clause --description "it is my repo" x-cmd
```

- **使用方法**:

```sh
x gh repo create <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo edit

リポジトリ設定を編集する


- **使用例**:

x-cmd リポジトリをプライベートリポジトリに変更する

```sh
x gh repo edit --access private user/x-cmd
```

リポジトリ "x-cmd" の名前を "myrepo" に変更する

```sh
x gh repo edit --name myrepo user/x-cmd
```

x-cmd リポジトリのデフォルトブランチを 'main' に変更し、Issue の作成を無効にする

```sh
x gh repo edit --default_branch main --no_issues user/x-cmd
```

- **使用方法**:

```sh
x gh repo edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | '&lt;所有者パス&gt;/&lt;リポジトリパス&gt;' |


### x gh repo rename

リポジトリの名前を変更する


- **使用例**:

リポジトリ &lt;owner&gt;/&lt;old_name&gt; の名前を変更 =&gt; &lt;new_name&gt;

```sh
x gh repo rename -r <owner>/<old_name> <new_name>
```

- **使用方法**:

```sh
x gh repo rename <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リポジトリの改名 |


### x gh repo rm

リポジトリを削除する


- **使用例**:

&lt;owner&gt;/&lt;repo&gt; リポジトリを削除する

```sh
x gh repo rm <owner>/<repo>
```

- **使用方法**:

```sh
x gh repo rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo browse

リポジトリをウェブブラウザで開く


- **使用方法**:

```sh
x gh repo browse|b <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gh repo cl

GitHub からリポジトリをクローンする


- **使用方法**:

```sh
x gh repo cl|clone <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `#2` | ディレクトリ |


### x gh repo fork

GitHub からリポジトリをフォークする


- **使用例**:

&lt;owner/repo&gt; リポジトリを現在のユーザーのリポジトリにフォークする

```sh
x gh repo fork <owner/repo>
```

- **使用方法**:

```sh
x gh repo fork <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 対象リポジトリ &lt;ownerPath&gt;/&lt;RepoPath&gt; |


### x gh repo download

GitHub からリポジトリのソースアーカイブをダウンロードする


- **使用例**:

&lt;owner&gt;/&lt;repo&gt; リポジトリのデフォルトブランチの tar アーカイブをカレントディレクトリにダウンロードします

```sh
x gh repo download <owner>/<repo>
```

&lt;owner&gt;/&lt;repo&gt; リポジトリの指定した ref &lt;commit SHA&#124;branch&#124;tag&gt; の zip アーカイブをカレントディレクトリにダウンロードします

```sh
x gh repo download <owner>/<repo>@<git_ref> ./<repo>.zip
```

&lt;owner&gt;/&lt;repo&gt; リポジトリをダウンロードし、アーカイブファイルをディレクトリパス &lt;dir&gt; に展開します

```sh
x gh repo download <owner>/<repo> ./<dir>
```

- **使用方法**:

```sh
x gh repo download <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt;/&lt;RepoPath&gt; (デフォルトブランチ) または &lt;ownerPath&gt;/&lt;RepoPath&gt;@&lt;ref&gt; |
| `#2` | .tar.gz または .zip アーカイブファイルのパス、またはアーカイブをディレクトリパスに展開 |


### x gh repo apply

宣言的設定でリポジトリを管理する


- **使用例**:

repo.yml の宣言的設定でリポジトリを管理する

```sh
x gh repo apply ./repo.yml
```

repo.yml の宣言的設定でリポジトリを管理し、設定内のユーザー 'bot' のエイリアス名を 'x-cmd-bot' に置き換えます

```sh
x gh repo apply ./repo.yml bot=x-cmd-bot
```

宣言的設定で標準入力の設定データからリポジトリを管理する

```sh
cat ./repo.yml | x gh repo apply -
```

- **使用方法**:

```sh
x gh repo apply <#1> <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 宣言ファイルのパス (yml, json)、標準入力 '-' |
| `#n` | エイリアス置換リスト |


### x gh repo team

リポジトリのチームを表示する


- **使用方法**:

```sh
x gh repo team
```