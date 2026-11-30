---
url: /ja/mod/gt/org.md
---
# x gt org

組織管理

## 使用例

ユーザーが所属するすべての組織を一覧表示する

```sh
x gt org ls
```

&lt;org&gt; に &lt;user&gt; を追加し管理者権限を付与する

```sh
x gt org membership add --org <org> --role admin <user>
```

対話式 UI で組織配下の公開リポジトリをすべて一覧表示する

```sh
x gt org repo ls --type public x-cmd
```

&lt;org_path&gt; 組織に &lt;repo_name&gt; リポジトリを作成する

```sh
x gt org repo create <org_path>/<repo_name>
```

x-cmd 組織でラベルが "bug" のクローズ済み issue を表示する

```sh
x gt org issue --labels bug --state closed --org x-cmd
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gt org ls](#x-gt-org-ls) | すべての組織を一覧表示する |
| [x gt org info](#x-gt-org-info) | 組織の情報を表示する |
| [x gt org create](#x-gt-org-create) | 組織を作成する |
| [x gt org membership](#x-gt-org-membership) | 組織のメンバー管理 |
| [x gt org repo](#x-gt-org-repo) | 組織のリポジトリ管理 |
| [x gt org issue](#x-gt-org-issue) | 組織の issue を一覧表示する |
| [x gt org apply](#x-gt-org-apply) | 宣言的な設定で組織を管理する |


### x gt org ls

すべての組織を一覧表示する


- **使用例**:

このユーザーが所属するすべての組織を一覧表示する

```sh
x gt org ls
```

- **使用方法**:

```sh
x gt org ls
```

### x gt org info

組織の情報を表示する


- **使用例**:

x-cmd 組織に関する情報を表示する

```sh
x gt org info x-cmd
```

- **使用方法**:

```sh
x gt org info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 組織のパス |


### x gt org create

組織を作成する


- **使用例**:

&lt;org&gt; という名前の組織を作成する

```sh
x gt org create <org>
```

- **使用方法**:

```sh
x gt org create <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 組織名 |


### x gt org membership

組織のメンバー管理


- **使用例**:

インタラクティブ UI ですべての組織メンバーを一覧表示する

```sh
x gt org membership ls --org x-cmd
```

&lt;org&gt; に &lt;user&gt; をメンバーとして追加し、管理者権限を付与する

```sh
x gt org membership add --org <org> --role admin <user>
```

組織 &lt;org&gt; からメンバー &lt;user&gt; を削除する

```sh
x gt org membership rm --org <org> <user>
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gt org membership ls](#x-gt-org-membership-ls) | インタラクティブ UI で組織のメンバーを表示する |
| [x gt org membership ll](#x-gt-org-membership-ll) | 組織のメンバーを一覧表示する |
| [x gt org membership info](#x-gt-org-membership-info) | チームメンバーシップの情報を表示する |
| [x gt org membership add](#x-gt-org-membership-add) | 組織にメンバーを追加する |
| [x gt org membership edit](#x-gt-org-membership-edit) | 組織メンバーの権限を更新する |
| [x gt org membership rm](#x-gt-org-membership-rm) | 組織からメンバーを削除する |


### x gt org membership ls

インタラクティブ UI で組織のメンバーを表示する


- **使用例**:

インタラクティブ UI で x-cmd 組織のすべてのメンバーを一覧表示する

```sh
x gt org membership ls --org x-cmd
```

- **使用方法**:

```sh
x gt org membership|member ls [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--org` &lt;org_path&gt; | 組織スペースのアドレス |
| `--role` &lt;all,member,admin"&gt; | メンバー権限フィルター |
| `--page` &lt;num&gt; | 対象ページ |
| `--per_page` &lt;num&gt; | 1ページあたりのデータ数 |
| `--json`, `-j` | 生の JSON データを出力する |
| `--csv` | CSV データを出力する |
| `--yml` | YML データを出力する |


### x gt org membership ll

組織のメンバーを一覧表示する


- **使用例**:

ターミナルテーブルで x-cmd 組織のすべてのメンバーを一覧表示する

```sh
x gt org membership ll --org x-cmd
```

- **使用方法**:

```sh
x gt org membership|member ll [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--org` &lt;org_path&gt; | 組織スペースのアドレス |
| `--role` &lt;all,member,admin"&gt; | メンバー権限フィルター |
| `--page` &lt;num&gt; | 対象ページ |
| `--per_page` &lt;num&gt; | 1ページあたりのデータ数 |
| `--json`, `-j` | 生の JSON データを出力する |
| `--csv` | CSV データを出力する |
| `--yml` | YML データを出力する |


### x gt org membership info

チームメンバーシップの情報を表示する


- **使用例**:

組織 &lt;org&gt; におけるメンバー &lt;user&gt; の情報を表示する

```sh
x gt org membership info --org <org> <user>
```

- **使用方法**:

```sh
x gt org membership|member info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーのログインパス |


### x gt org membership add

組織にメンバーを追加する


- **使用例**:

&lt;org&gt; に &lt;user&gt; をメンバーとして追加する

```sh
x gt org membership add --org <org> <user>
```

&lt;org&gt; に &lt;user&gt; をメンバーとして追加し、管理者権限を付与する

```sh
x gt org membership add --org <org> --role admin <user>
```

- **使用方法**:

```sh
x gt org membership|member add <#n> <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` |  |
| `#1` | ユーザーのログインパス |


### x gt org membership edit

組織メンバーの権限を更新する


- **使用例**:

組織 &lt;org&gt; のメンバー &lt;user&gt; を管理者権限に変更する

```sh
x gt org membership edit --org <org> --role admin <user>
```

- **使用方法**:

```sh
x gt org membership|member edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーのログインパス |


### x gt org membership rm

組織からメンバーを削除する


- **使用例**:

組織 &lt;org&gt; からメンバー &lt;user&gt; を削除する

```sh
x gt org membership rm --org <org> <user>
```

- **使用方法**:

```sh
x gt org membership|member rm <#1> <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーのログインパス |
| `#n` |  |


### x gt org repo

組織のリポジトリ管理


- **使用例**:

組織 &lt;org_path&gt; に &lt;repo_name&gt; リポジトリを作成する

```sh
x gt org repo create <org_path>/<repo_name>
```

x-cmd リポジトリをプライベートリポジトリに変更する

```sh
x gt org repo edit --access private x-cmd/x-cmd
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gt org repo ls](#x-gt-org-repo-ls) | インタラクティブ UI で組織のリポジトリを表示する |
| [x gt org repo ll](#x-gt-org-repo-ll) | 組織のリポジトリを一覧表示する |
| [x gt org repo create](#x-gt-org-repo-create) | 組織のリポジトリを作成する |
| [x gt org repo edit](#x-gt-org-repo-edit) | 組織リポジトリの設定を編集する |


### x gt org repo ls

インタラクティブ UI で組織のリポジトリを表示する


- **使用例**:

組織配下のすべての公開リポジトリをインタラクティブ UI で一覧表示する

```sh
x gt org repo ls --type public x-cmd
```

- **使用方法**:

```sh
x gt org repo ls [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 組織のパス |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--type` &lt;all,private,public&gt; | タイプで絞り込み |
| `--page` &lt;num&gt; | 対象ページ |
| `--per_page` &lt;num&gt; | 1ページあたりのデータ数 |
| `--json`, `-j` | 生の JSON データを出力する |


### x gt org repo ll

組織のリポジトリを一覧表示する


- **使用例**:

組織配下のすべての公開リポジトリを表形式で一覧表示する

```sh
x gt org repo ll --type public x-cmd
```

- **使用方法**:

```sh
x gt org repo ll [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 組織のパス |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--type` &lt;all,private,public&gt; | タイプで絞り込み |
| `--page` &lt;num&gt; | 対象ページ |
| `--per_page` &lt;num&gt; | 1ページあたりのデータ数 |
| `--json`, `-j` | 生の JSON データを出力する |


### x gt org repo create

組織のリポジトリを作成する


- **使用例**:

組織 &lt;org_path&gt; に &lt;repo_name&gt; リポジトリを作成する

```sh
x gt org repo create <org_path>/<repo_name>
```

組織 &lt;org_path&gt; に &lt;repo_name&gt; リポジトリを作成する

```sh
x gt org repo create --org <org_path> <repo_name>
```

- **使用方法**:

```sh
x gt org repo create [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リポジトリ名 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--org` &lt;org_path&gt; | 組織スペースのパス |
| `-p`, `--path` &lt;path&gt; | リポジトリのパス |
| `--description` &lt;desc&gt; | リポジトリの説明 |
| `--homepage` &lt;url&gt; | リポジトリのホームページ |
| `--gitignore_template` &lt;template_name&gt; | Git Ignore テンプレート |
| `--license_template` &lt;license_name&gt; | ライセンステンプレート |
| `--json`, `-j` | 生の JSON データを出力する |
| `--no_issue` | リポジトリの Issue を無効化する |
| `--no_wiki` | リポジトリの Wiki を無効化する |
| `--no_comment` | リポジトリへのコメントを無効化する |
| `--auto_init` | README 付きでリポジトリを初期化する |


### x gt org repo edit

組織リポジトリの設定を編集する


- **使用例**:

x-cmd リポジトリをプライベートリポジトリに変更する

```sh
x gt org repo edit --access private x-cmd/x-cmd
```

リポジトリ "x-cmd" の名前を "myrepo" に変更する

```sh
x gt org repo edit --name myrepo x-cmd/x-cmd
```

- **使用方法**:

```sh
x gt org repo edit|ed [FLAGS] <#1>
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


### x gt org issue

組織の issue を一覧表示する


- **使用例**:

x-cmd 組織の issue を一覧表示する

```sh
x gt org issue --org x-cmd
```

x-cmd 組織でラベル "bug" が付いた終了済み issue を表示する

```sh
x gt org issue --labels bug --state closed --org x-cmd
```

- **使用方法**:

```sh
x gt org issue [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--org` &lt;org_path&gt; | 組織パス |
| `--direction` &lt;asc,desc&gt; | ソート方向 |
| `--sort` &lt;created,updated&gt; | ソート方法 |
| `--state` &lt;open,progressing,closed,rejected&gt; | イシューの状態 |
| `--filter` &lt;assigned,created,all&gt; | イシューのフィルタ |
| `--labels` &lt;label(separator ,)&gt; | ラベルのフィルタ |
| `--page` &lt;num&gt; | 対象ページ |
| `--per_page` &lt;num&gt; | ページあたりのデータ数 |
| `--json`, `-j` | 生の JSON データを出力する |


### x gt org apply

宣言的な設定で組織を管理する


- **使用例**:

宣言的な設定ファイル org.yml で組織を管理する

```sh
x gt org apply ./org.yml
```

宣言的な設定ファイル org.yml で組織を管理し、設定内のユーザー 'bot' を別名 'x-cmd-bot' にする

```sh
x gt org apply ./org.yml bot=x-cmd-bot
```

標準入力の宣言的な設定データで組織を管理する

```sh
cat ./org.yml | x gt org apply -
```

- **使用方法**:

```sh
x gt org apply <#1> <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 宣言ファイルのパス (yml, json)、stdin '-' |
| `#n` | エイリアス名のリスト |
