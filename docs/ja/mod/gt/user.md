---
url: /ja/mod/gt/user.md
---
# x gt user

ユーザー管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gt user info](#x-gt-user-info) | ユーザー情報を表示する |
| [x gt user email](#x-gt-user-email) | 現在のユーザーのメールアドレスを一覧表示 |
| [x gt user issue](#x-gt-user-issue) | ユーザーの issue を一覧表示 |
| [x gt user ssh](#x-gt-user-ssh) | ユーザーの公開鍵管理 |
| [x gt user repo](#x-gt-user-repo) | ユーザーのリポジトリ管理 |


### x gt user info

ユーザー情報を表示する


- **使用例**:

現在のユーザー情報を表示する

```sh
x gt user info
```

&lt;username&gt; ユーザー情報を表示する

```sh
x gt user info <username>
```

- **使用方法**:

```sh
x gt user info [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーログイン |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--json`, `-j` | 生の JSON データを出力する |


### x gt user email

現在のユーザーのメールアドレスを一覧表示


- **使用方法**:

```sh
x gt user email [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--page` &lt;num&gt; | 対象ページ |
| `--per_page` &lt;num&gt; | 1ページあたりのデータ数 |
| `--json`, `-j` | 生の JSON データを出力する |


### x gt user issue

ユーザーの issue を一覧表示


- **使用方法**:

```sh
x gt user issue [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--filter` &lt;assigned,created,all&gt; | issue フィルター |
| `--state` &lt;state&gt; | issue の状態 |
| `--direction` &lt;desc,asc&gt; | ソート方向 |
| `--labels` &lt;labels(separator ,)&gt; | ラベルで絞り込み |
| `--since` &lt;ISO 8601&gt; | 更新の開始時刻 |
| `--schedule` &lt;ISO 8601&gt; | 予定開始日 |
| `--deadline` &lt;ISO 8601&gt; | 予定締切日 |
| `--created_at` &lt;ISO 8601&gt; | issue 作成時刻 |
| `--finished_at` &lt;ISO 8601&gt; | issue 完了時刻 |
| `--page` &lt;num&gt; | 対象ページ |
| `--per_page` &lt;num&gt; | 1ページあたりのデータ数 |
| `--json`, `-j` | 生の JSON データを出力する |


### x gt user ssh

ユーザーの公開鍵管理


- **使用例**:

現在のユーザーの SSH 公開鍵を一覧表示

```sh
x gt user ssh ls
```

stdin で公開鍵を渡して SSH 公開鍵を作成

```sh
cat ~/.ssh/id_rsa.pub | x gt user ssh create -
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gt user ssh ls](#x-gt-user-ssh-ls) | ユーザーの SSH 公開鍵を一覧表示 |
| [x gt user ssh create](#x-gt-user-ssh-create) | ユーザーの SSH 公開鍵を作成 |
| [x gt user ssh info](#x-gt-user-ssh-info) | SSH 公開鍵の情報を出力 |
| [x gt user ssh rm](#x-gt-user-ssh-rm) | ユーザーの SSH 公開鍵を削除 |


### x gt user ssh ls

ユーザーの SSH 公開鍵を一覧表示


- **使用方法**:

```sh
x gt user ssh ls [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザー名を指定する. デフォルトは現在のユーザー |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--page` &lt;num&gt; | 対象ページ |
| `--per_page` &lt;num&gt; | 1ページあたりのデータ数 |
| `--json`, `-j` | 生の JSON データを出力する |
| `--csv` | csv データを出力する |
| `--yml` | yml データを出力する |


### x gt user ssh create

ユーザーの SSH 公開鍵を作成


- **使用例**:

SSH 公開鍵を作成し、キーのタイトルを &lt;title&gt; にする

```sh
x gt user ssh create --title <title> "ssh-rsa ..."
```

stdin で SSH 公開鍵を渡して作成

```sh
cat ~/.ssh/id_rsa.pub | x gt user ssh create -
```

- **使用方法**:

```sh
x gt user ssh create [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | SSH 公開鍵、stdin '-' |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--title` &lt;title&gt; | 新しいキーの説明的な名前. デフォルトはキーのプレフィックス |
| `--json`, `-j` | 生の JSON データを出力する |


### x gt user ssh info

SSH 公開鍵の情報を出力


- **使用方法**:

```sh
x gt user ssh info [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 公開鍵 ID (`x gt user ssh ls` で取得) |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--json`, `-j` | 生の JSON データを出力する |


### x gt user ssh rm

ユーザーの SSH 公開鍵を削除


- **使用方法**:

```sh
x gt user ssh rm [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 公開鍵 ID (`x gt user ssh ls` で取得) |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--yes`, `-y` | 削除確認プロンプトを無視 |


### x gt user repo

ユーザーのリポジトリ管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gt user repo ll](#x-gt-user-repo-ll) | ユーザーのリポジトリを一覧表示 |
| [x gt user repo ls](#x-gt-user-repo-ls) | 対話型 UI でユーザーのリポジトリを表示 |
| [x gt user repo create](#x-gt-user-repo-create) | 現在のユーザーのリポジトリを作成 |


### x gt user repo ll

ユーザーのリポジトリを一覧表示


- **使用例**:

現在のユーザーのリポジトリを一覧表示

```sh
x gt user repo ls
```

&lt;username&gt; ユーザーのリポジトリを一覧表示

```sh
x gt user repo ls <username>
```

- **使用方法**:

```sh
x gt user repo ll [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーログイン |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--type` &lt;all,public,private&gt; | リポジトリ種別で絞り込み |
| `--affiliation` &lt;owner,organization_member...&gt; | リポジトリの所属関係で絞り込み |
| `--direction` &lt;direction_way&gt; | ソート方向 |
| `--sort` &lt;sort_way&gt; | ソート方法 |
| `--page` &lt;num&gt; | 対象ページ |
| `--per_page` &lt;num&gt; | 1ページあたりのデータ数 |
| `--json`, `-j` | 生の JSON データを出力する |
| `--csv` | csv データを出力する |
| `--yml` | yml データを出力する |


### x gt user repo ls

対話型 UI でユーザーのリポジトリを表示


- **使用例**:

対話型 UI で現在のユーザーのリポジトリを表示

```sh
x gt user repo ls
```

対話型 UI で &lt;username&gt; ユーザーのリポジトリを表示

```sh
x gt user repo ls <username>
```

- **使用方法**:

```sh
x gt user repo ls [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ユーザーログイン |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--type` &lt;all,public,private&gt; | リポジトリ種別で絞り込み |
| `--affiliation` &lt;owner,organization_member...&gt; | リポジトリの所属関係で絞り込み |
| `--direction` &lt;direction_way&gt; | ソート方向 |
| `--sort` &lt;sort_way&gt; | ソート方法 |
| `--page` &lt;num&gt; | 対象ページ |
| `--per_page` &lt;num&gt; | 1ページあたりのデータ数 |


### x gt user repo create

現在のユーザーのリポジトリを作成


- **使用方法**:

```sh
x gt user repo create [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リポジトリ名 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--access` &lt;private,public&gt; | リポジトリのアクセス権 |
| `-p`, `--path` &lt;path&gt; | リポジトリのパス |
| `--description` &lt;desc&gt; | リポジトリの説明 |
| `--homepage` &lt;url&gt; | リポジトリのホームページ |
| `--gitignore_template` &lt;template_name&gt; | Git Ignore テンプレート |
| `--license_template` &lt;license_name&gt; | ライセンステンプレート |
| `--no_issue` | リポジトリの issue を無効化 |
| `--no_wiki` | リポジトリの wiki を無効化 |
| `--no_comment` | リポジトリのコメントを無効化 |
| `--auto_init` | README でリポジトリを初期化 |
| `--json`, `-j` | 生の JSON データを出力する |
