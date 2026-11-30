---
url: /ja/mod/gt/enterprise.md
---
# x gt enterprise

企業管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gt enterprise ls](#x-gt-enterprise-ls) | すべての企業を一覧表示 |
| [x gt enterprise info](#x-gt-enterprise-info) | 企業の詳細情報を表示 |
| [x gt enterprise repo](#x-gt-enterprise-repo) | 企業リポジトリ管理 |
| [x gt enterprise member](#x-gt-enterprise-member) | 企業メンバー管理 |
| [x gt enterprise issue](#x-gt-enterprise-issue) | 企業 Issue 管理 |


### x gt enterprise ls

すべての企業を一覧表示


- **使用方法**:

```sh
x gt enterprise|ent ls
```

### x gt enterprise info

企業の詳細情報を表示


- **使用方法**:

```sh
x gt enterprise|ent info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | エンタープライズスペースのアドレス |


### x gt enterprise repo

企業リポジトリ管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gt enterprise repo ls](#x-gt-enterprise-repo-ls) | 企業リポジトリを一覧表示 |
| [x gt enterprise repo ll](#x-gt-enterprise-repo-ll) | インタラクティブ UI で企業リポジトリを表示 |
| [x gt enterprise repo create](#x-gt-enterprise-repo-create) | 企業リポジトリを作成 |


### x gt enterprise repo ls

企業リポジトリを一覧表示


- **使用方法**:

```sh
x gt enterprise|ent repo ls [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | エンタープライズスペースのアドレス |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--type` &lt;all,public,internal,private&gt; | リポジトリの種類で絞り込み |
| `--page` &lt;num&gt; | 対象ページ |
| `--per_page` &lt;num&gt; | 1ページあたりのデータ数 |
| `--direct` | 直接関連リポジトリのみ取得 |
| `--json`, `-j` | 生の JSON データを出力 |
| `--csv` | CSV データを出力 |
| `--yml` | YML データを出力 |


### x gt enterprise repo ll

インタラクティブ UI で企業リポジトリを表示


- **使用方法**:

```sh
x gt enterprise|ent repo ll [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | エンタープライズスペースのアドレス |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo_type` &lt;all&#124;public&#124;internal&#124;private&gt; | 種類 |
| `--page` &lt;num&gt; | 対象ページ |
| `--per_page` &lt;num&gt; | 1ページあたりのデータ数 |
| `--direct` | 直接関連リポジトリのみ取得 |
| `--json`, `-j` | 生の JSON データを出力 |
| `--csv` | CSV データを出力 |
| `--yml` | YML データを出力 |


### x gt enterprise repo create

企業リポジトリを作成


- **使用例**:

企業 &lt;enterprise&gt; に &lt;repo_name&gt; リポジトリを作成

```sh
x gt enterprise repo create <enterprise>/<repo_name>
```

企業 &lt;enterprise&gt; に &lt;repo_name&gt; リポジトリを作成

```sh
x gt enterprise repo create --enterprise <enterprise> <repo_name>
```

- **使用方法**:

```sh
x gt enterprise|ent repo create [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リポジトリ名 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--enterprise`, `-e` &lt;enterprise_address&gt; | エンタープライズスペースのアドレス |
| `-p`, `--path` &lt;repo_path&gt; | リポジトリのパス |
| `--access` &lt;private,public,innerSource&gt; | リポジトリへのアクセス |
| `--description` &lt;desc&gt; | 説明 |
| `--homepage` &lt;url&gt; | ホームページ |
| `--gitignore_template` &lt;template_name&gt; | Git Ignore テンプレート |
| `--license_template` &lt;license_name&gt; | ライセンステンプレート |
| `--project_creator` &lt;username&gt; | リポジトリ管理者 |
| `--members` &lt;login or email(separator ,)&gt; | メンバー(ユーザー名またはメール) |
| `--no_issue` | リポジトリの Issue を禁止 |
| `--no_wiki` | リポジトリの Wiki を禁止 |
| `--no_comment` | リポジトリのコメントを禁止 |
| `--auto_init` | README でリポジトリを初期化 |
| `--outsourced` | リポジトリを委託扱いに設定 |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt enterprise member

企業メンバー管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gt enterprise member ls](#x-gt-enterprise-member-ls) | インタラクティブ UI で企業メンバーのリポジトリを表示 |
| [x gt enterprise member ll](#x-gt-enterprise-member-ll) | 企業メンバーを一覧表示 |
| [x gt enterprise member add](#x-gt-enterprise-member-add) | 企業メンバーを追加 |
| [x gt enterprise member edit](#x-gt-enterprise-member-edit) | 企業メンバー情報を編集 |
| [x gt enterprise member info](#x-gt-enterprise-member-info) | メンバー 사용자情報を表示 |
| [x gt enterprise member rm](#x-gt-enterprise-member-rm) | メンバーを削除 |


### x gt enterprise member ls

インタラクティブ UI で企業メンバーのリポジトリを表示


- **使用方法**:

```sh
x gt enterprise|ent member ls [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | エンタープライズスペースのアドレス |
| `--role` &lt;all&#124;member&#124;admin&gt; | ロールの種類で絞り込み |
| `--page` &lt;num&gt; | 対象ページ |
| `--per_page` &lt;num&gt; | 1ページあたりのデータ数 |
| `--json`, `-j` | 生の JSON データを出力 |
| `--csv` | CSV データを出力 |
| `--yml` | YML データを出力 |


### x gt enterprise member ll

企業メンバーを一覧表示


- **使用方法**:

```sh
x gt enterprise|ent member ll [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | エンタープライズスペースのアドレス |
| `--role` &lt;all&#124;member&#124;admin&gt; | ロールの種類で絞り込み |
| `--page` &lt;num&gt; | 対象ページ |
| `--per_page` &lt;num&gt; | 1ページあたりのデータ数 |
| `--json`, `-j` | 生の JSON データを出力 |
| `--csv` | CSV データを出力 |
| `--yml` | YML データを出力 |


### x gt enterprise member add

企業メンバーを追加


- **使用方法**:

```sh
x gt enterprise|ent member add [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーログインアドレス |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | エンタープライズスペースのアドレス |
| `--role` &lt;member&#124;admin&#124;outsourced&gt; | メンバーロール |
| `--email` &lt;email&gt; | メンバーのメールアドレス |
| `--name` &lt;mark_name&gt; | メンバーの本名(ニックネーム) |


### x gt enterprise member edit

企業メンバー情報を編集


- **使用方法**:

```sh
x gt enterprise|ent member edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーログインアドレス |


### x gt enterprise member info

メンバー 사용자情報を表示


- **使用方法**:

```sh
x gt enterprise|ent member info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーログインアドレス |


### x gt enterprise member rm

メンバーを削除


- **使用方法**:

```sh
x gt enterprise|ent member rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーログインアドレス |


### x gt enterprise issue

企業 Issue 管理


- **使用例**:

企業 &lt;enterprise&gt; で担当者 &lt;username&gt; の未解決 Issue をすべて表示

```sh
x gt enterprise issue ls --enterprise <enterprise> --assignee <username>
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gt enterprise issue ls](#x-gt-enterprise-issue-ls) | 企業 Issue を一覧表示 |
| [x gt enterprise issue info](#x-gt-enterprise-issue-info) | 企業 Issue の情報を取得 |


### x gt enterprise issue ls

企業 Issue を一覧表示


- **使用方法**:

```sh
x gt enterprise|ent issue ls [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--enterprise`, `-e` &lt;ent_address&gt; | エンタープライズスペースのアドレス |
| `--direction` &lt;asc,desc&gt; | 並び順 |
| `--sort` &lt;created,updated&gt; | 並び替え方法 |
| `--state` &lt;open,progressing,closed,rejected&gt; | Issue のステータス |
| `--labels` &lt;label(separator ,)&gt; | ラベルで絞り込み |
| `--milestone` &lt;id&gt; | マイルストーン ID |
| `--assignee` &lt;username&gt; | 担当者 |
| `--creator` &lt;username&gt; | 作成者 |
| `--program` &lt;project_name&gt; | プログラム名 |
| `--page` &lt;num&gt; | 対象ページ |
| `--per_page` &lt;num&gt; | 1ページあたりのデータ数 |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt enterprise issue info

企業 Issue の情報を取得


- **使用方法**:

```sh
x gt enterprise|ent issue info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Issue 番号(大文字小文字を区別。# は付けない) |
