---
url: /ja/mod/gt/issue.md
---
# x gt issue

Issue 管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gt issue ls](#x-gt-issue-ls) | issue を一覧表示 |
| [x gt issue info](#x-gt-issue-info) | issue の情報を取得 |
| [x gt issue create](#x-gt-issue-create) | issue を作成 |
| [x gt issue edit](#x-gt-issue-edit) | issue を編集 |


### x gt issue ls

オーナー별로 issue を一覧表示



`x gt issue ls` はもっと便利に使うための複合コマンドです
* `x gt user issue`
* `x gt repo issue ls`
* `x gt enterprise issue ls`

より細かい制御オプションが必要な場合やスクリプトで使う場合は、それらのコマンドを使用してください


- **使用例**:

現在のユーザーの issue を一覧表示

```sh
x gt issue ls
```

&lt;owner/repo&gt; リポジトリの issue を一覧表示

```sh
x gt issue ls <owner/repo>
```

&lt;enterprise_address&gt; 企業の issue を一覧表示

```sh
x gt issue ls <enterprise_address>
```

- **使用方法**:

```sh
x gt issue ls [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | オーナーパス(enterprise&#124;owner/repo)[オプション: 現在のユーザーを使用] |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--direction` &lt;asc,desc&gt; | ソート方向 |
| `--state` &lt;open,progressing,closed,rejected&gt; | issue の状態 |
| `--labels` &lt;label(separator ,)&gt; | ラベルフィルタ |
| `--page` &lt;num&gt; | 対象ページ |
| `--per_page` &lt;num&gt; | 1 ページあたりのデータ数 |
| `--json`, `-j` | 生の JSON データを出力する |


### x gt issue info

issue の情報を取得



`x gt issue info` はもっと便利に使うための複合コマンドです
* `x gt repo issue info`
* `x gt enterprise issue info`

より細かい制御オプションが必要な場合やスクリプトで使う場合は、それらのコマンドを使用してください


- **使用例**:

&lt;owner&gt;/&lt;repo&gt; リポジトリから &lt;issue_number&gt; issue の情報を取得

```sh
x gt issue info --owner <owner>/<repo> <issue_number>
```

&lt;owner&gt;/&lt;repo&gt; リポジトリから &lt;issue_number&gt; issue の情報を取得

```sh
x gt issue info <owner>/<repo>/<issue_number>
```

&lt;enterprise_address&gt; 企業から &lt;issue_number&gt; issue の情報を取得

```sh
x gt issue info --owner <enterprise_address> <issue_number>
```

&lt;enterprise_address&gt; 企業から &lt;issue_number&gt; issue の情報を取得

```sh
x gt issue info <enterprise_address>/<issue_number>
```

- **使用方法**:

```sh
x gt issue info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | issue 番号 (大文字小文字を区別、# なしで指定) |


### x gt issue create

issue を作成


- **使用方法**:

```sh
x gt issue create [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--owner` &lt;path&gt; | オーナー名を指定 (enterprise,ownerPath/RepoPath) |
| `--title` &lt;title&gt; | issue のタイトル |
| `--body` &lt;str&gt; | issue の説明 (markdown 対応) |
| `--type` &lt;issue_type&gt; | カスタム issue タイプ（企業のデフォルトは「タスク」） |
| `--assignee` &lt;user_login&gt; | issue の担当者 |
| `--collaborators` &lt;user_login(separator ,)&gt; | issue の共同作業者 |
| `--milestone` &lt;id&gt; | マイルストーン ID |
| `--labels` &lt;label(separator ,)&gt; | issue のラベル |
| `--program` &lt;id&gt; | プロジェクト ID |
| `--security` | issue をプライベートとしてマーク |
| `--json`, `-j` | 生の JSON データを出力する |


### x gt issue edit

issue を編集


- **使用例**:

&lt;enterprise_address&gt; 企業の &lt;issue_number&gt; issue の状態を進行中に変更

```sh
x gt issue edit --owner <enterprise_address> --state progressing <issue_number>
```

- **使用方法**:

```sh
x gt issue edit|ed [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | issue 番号 (大文字小文字を区別、# なしで指定) |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--owner` &lt;path&gt; | オーナー名を指定 (enterprise,ownerPath/RepoPath) |
| `--state` &lt;open,progressing,closed&gt; | issue の状態 |
| `--title` &lt;title&gt; | issue のタイトル |
| `--body` &lt;str&gt; | issue の説明 (markdown 対応) |
| `--type` &lt;issue_type&gt; | カスタム issue タイプ（企業のデフォルトは「タスク」） |
| `--assignee` &lt;user_login&gt; | issue の担当者 |
| `--collaborators` &lt;user_login(separator ,)&gt; | issue の共同作業者 |
| `--milestone` &lt;id&gt; | マイルストーン ID |
| `--labels` &lt;label(separator ,)&gt; | issue のラベル |
| `--program` &lt;id&gt; | プロジェクト ID |
| `--security` | issue をプライベートとしてマーク |
| `--json`, `-j` | 生の JSON データを出力する |
