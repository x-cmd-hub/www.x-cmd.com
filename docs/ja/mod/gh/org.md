---
url: /ja/mod/gh/org.md
---
# x gh org

組織管理

## 使用例

ユーザーが所属するすべての組織を一覧表示する

```sh
x gh org ls
```

メンバー &lt;user&gt; を &lt;org&gt; に追加し、管理者権限を付与する

```sh
x gh org membership add --org <org> --role admin <user>
```

対話型 UI で組織配下のすべての公開リポジトリを一覧表示する

```sh
x gh org repo ls --type public x-cmd
```

&lt;org_path&gt; 組織に &lt;repo_name&gt; リポジトリを作成する

```sh
x gh org repo create <org_path>/<repo_name>
```

x-cmd 組織でラベルが "bug" の閉じられた issue を表示する

```sh
x gh org issue --labels bug --state closed --org x-cmd
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gh org ls](#x-gh-org-ls) | すべての組織を一覧表示する |
| [x gh org info](#x-gh-org-info) | 組織の情報を表示する |
| [x gh org membership](#x-gh-org-membership) | 組織のメンバー管理 |
| [x gh org repo](#x-gh-org-repo) | 組織のリポジトリ管理 |
| [x gh org issue](#x-gh-org-issue) | 組織の issue を一覧表示する |
| [x gh org apply](#x-gh-org-apply) | 宣言的な設定で組織を管理する |


### x gh org ls

すべての組織を一覧表示する


- **使用例**:

このユーザーが所属するすべての組織を一覧表示する

```sh
x gh org ls
```

&lt;user&gt; が所属するすべての組織を一覧表示する

```sh
x gh org ls --user <user>
```

- **使用方法**:

```sh
x gh org ls
```

### x gh org info

組織の情報を表示する


- **使用例**:

x-cmd 組織に関する情報を表示する

```sh
x gh org info x-cmd
```

- **使用方法**:

```sh
x gh org info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 組織のパス |


### x gh org membership

組織のメンバー管理


- **使用例**:

インタラクティブ UI ですべての組織メンバーを一覧表示する

```sh
x gh org membership ls --org x-cmd
```

&lt;org&gt; に &lt;user&gt; をメンバーとして追加し、管理者権限を付与する

```sh
x gh org membership add --org <org> --role admin <user>
```

組織 &lt;org&gt; からメンバー &lt;user&gt; を削除する

```sh
x gh org membership rm --org <org> <user>
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gh org membership ls](#x-gh-org-membership-ls) | インタラクティブ UI で組織のメンバーを表示する |
| [x gh org membership ll](#x-gh-org-membership-ll) | 組織のメンバーを一覧表示する |
| [x gh org membership add](#x-gh-org-membership-add) | 組織にメンバーを追加する |
| [x gh org membership edit](#x-gh-org-membership-edit) | 組織メンバーの権限を更新する |
| [x gh org membership info](#x-gh-org-membership-info) | チームメンバーシップの情報を表示する |
| [x gh org membership rm](#x-gh-org-membership-rm) | 組織からメンバーを削除する |


### x gh org membership ls

インタラクティブ UI で組織のメンバーを表示する


- **使用例**:

インタラクティブ UI で x-cmd 組織のすべてのメンバーを一覧表示する

```sh
x gh org membership ls --org x-cmd
```

- **使用方法**:

```sh
x gh org membership|member ls
```

### x gh org membership ll

組織のメンバーを一覧表示する


- **使用例**:

ターミナルテーブルで x-cmd 組織のすべてのメンバーを一覧表示する

```sh
x gh org membership ll --org x-cmd
```

- **使用方法**:

```sh
x gh org membership|member ll
```

### x gh org membership add

組織にメンバーを追加する


- **使用例**:

&lt;org&gt; に &lt;user&gt; をメンバーとして追加する

```sh
x gh org membership add --org <org> <user>
```

&lt;org&gt; に &lt;user&gt; をメンバーとして追加し、管理者権限を付与する

```sh
x gh org membership add --org <org> --role admin <user>
```

- **使用方法**:

```sh
x gh org membership|member add <#n> <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | ユーザーのログインパス |
| `#1` | ユーザーのログインパス |


### x gh org membership edit

組織メンバーの権限を更新する


- **使用例**:

組織 &lt;org&gt; のメンバー &lt;user&gt; を管理者権限に変更する

```sh
x gh org membership edit --org <org> --role admin <user>
```

- **使用方法**:

```sh
x gh org membership|member edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーのログインパス |


### x gh org membership info

チームメンバーシップの情報を表示する


- **使用例**:

組織 &lt;org&gt; におけるメンバー &lt;user&gt; の情報を表示する

```sh
x gh org membership info --org <org> <user>
```

- **使用方法**:

```sh
x gh org membership|member info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーのログインパス |


### x gh org membership rm

組織からメンバーを削除する


- **使用例**:

組織 &lt;org&gt; からメンバー &lt;user&gt; を削除する

```sh
x gh org membership rm --org <org> <user>
```

- **使用方法**:

```sh
x gh org membership|member rm <#1> <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーのログインパス |
| `#n` | ユーザーのログインパス |


### x gh org repo

組織のリポジトリ管理


- **使用例**:

組織 &lt;org_path&gt; に &lt;repo_name&gt; リポジトリを作成する

```sh
x gh org repo create <org_path>/<repo_name>
```

x-cmd リポジトリをプライベートリポジトリに変更する

```sh
x gh org repo edit --access private x-cmd/x-cmd
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gh org repo ls](#x-gh-org-repo-ls) | インタラクティブ UI で組織のリポジトリを表示する |
| [x gh org repo ll](#x-gh-org-repo-ll) | 組織のリポジトリを一覧表示する |
| [x gh org repo create](#x-gh-org-repo-create) | 組織のリポジトリを作成する |
| [x gh org repo edit](#x-gh-org-repo-edit) | 組織リポジトリの設定を編集する |


### x gh org repo ls

インタラクティブ UI で組織のリポジトリを表示する



::: tip `--type` は指定した種類のリポジトリを返します:
* forks: フォーク種類のリポジトリを返す
* sources: フォーク種類を除く自前のソースリポジトリを返す
* member: メンバーとして参加しているリポジトリを返す
:::


- **使用例**:

組織配下のすべての公開リポジトリをインタラクティブ UI で一覧表示する

```sh
x gh org repo ls --type public x-cmd
```

- **使用方法**:

```sh
x gh org repo ls <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 組織パス |


### x gh org repo ll

組織のリポジトリを一覧表示する



::: tip `--type` は指定した種類のリポジトリを返します:
* forks: フォーク種類のリポジトリを返す
* sources: フォーク種類を除く自前のソースリポジトリを返す
* member: メンバーとして参加しているリポジトリを返す
:::


- **使用例**:

組織配下のすべての公開リポジトリを表形式で一覧表示する

```sh
x gh org repo ll --type public x-cmd
```

- **使用方法**:

```sh
x gh org repo ll <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 組織パス |


### x gh org repo create

組織のリポジトリを作成する


- **使用例**:

組織 &lt;org_path&gt; に &lt;repo_name&gt; リポジトリを作成する

```sh
x gh org repo create <org_path>/<repo_name>
```

組織 &lt;org_path&gt; に &lt;repo_name&gt; リポジトリを作成する

```sh
x gh org repo create --org <org_path> <repo_name>
```

- **使用方法**:

```sh
x gh org repo create <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リポジトリ名 |


### x gh org repo edit

組織リポジトリの設定を編集する


- **使用例**:

x-cmd リポジトリをプライベートリポジトリに変更する

```sh
x gh org repo edit --access private x-cmd/x-cmd
```

リポジトリ "x-cmd" の名前を "myrepo" に変更する

```sh
x gh org repo edit --name myrepo x-cmd/x-cmd
```

- **使用方法**:

```sh
x gh org repo edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | '&lt;所有者パス&gt;/&lt;リポジトリパス&gt;' |


### x gh org issue

組織の issue を一覧表示する


- **使用例**:

x-cmd 組織の issue を一覧表示する

```sh
x gh org issue --org x-cmd
```

x-cmd 組織でラベル "bug" が付いた終了済み issue を表示する

```sh
x gh org issue --labels bug --state closed --org x-cmd
```

- **使用方法**:

```sh
x gh org issue
```

### x gh org apply

宣言的な設定で組織を管理する


- **使用例**:

宣言的な設定ファイル org.yml で組織を管理する

```sh
x gh org apply ./org.yml
```

宣言的な設定ファイル org.yml で組織を管理し、設定内のユーザー 'bot' のエイリアス名を 'x-cmd-bot' に置き換える

```sh
x gh org apply ./org.yml bot=x-cmd-bot
```

標準入力の宣言的な設定データで組織を管理する

```sh
cat ./org.yml | x gh org apply -
```

- **使用方法**:

```sh
x gh org apply <#1> <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 宣言ファイルのパス (yml, json)、stdin '-' |
| `#n` | エイリアス置換リスト |
