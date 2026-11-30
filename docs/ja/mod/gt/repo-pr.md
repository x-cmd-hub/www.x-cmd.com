---
url: /ja/mod/gt/repo-pr.md
---
# x gt repo pr

リポジトリのプルリクエスト管理

## 使用例

&lt;owner/repo&gt; のオープン状態の PR を一覧表示

```sh
x gt repo pr ls --repo <owner/repo>
```

レビューを通し、テストを通し、&lt;owner/repo&gt; の PR &lt;pr_number&gt; を squash マージ

```sh
x gt repo pr assign review --repo <owner/repo> <pr_number>
x gt repo pr tester test --repo <owner/repo> <pr_number>
x gt repo pr merge --repo <owner/repo> --merge_method squash <pr_number>

```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gt repo pr set](#x-gt-repo-pr-set) | リポジトリのレビュアーとテスターを設定 |
| [x gt repo pr ls](#x-gt-repo-pr-ls) | プルリクエストを一覧表示 |
| [x gt repo pr create](#x-gt-repo-pr-create) | プルリクエストを作成 |
| [x gt repo pr edit](#x-gt-repo-pr-edit) | プルリクエストを変更 |
| [x gt repo pr info](#x-gt-repo-pr-info) | プルリクエストの情報を表示 |
| [x gt repo pr log](#x-gt-repo-pr-log) | プルリクエストのログを一覧表示 |
| [x gt repo pr commit](#x-gt-repo-pr-commit) | プルリクエストのコミットメッセージを一覧表示 |
| [x gt repo pr web](#x-gt-repo-pr-web) | プルリクエストをブラウザで開く |
| [x gt repo pr merge](#x-gt-repo-pr-merge) | プルリクエストをマージ |
| [x gt repo pr assign](#x-gt-repo-pr-assign) | リポジトリのプルリクエストのレビュアー管理 |
| [x gt repo pr tester](#x-gt-repo-pr-tester) | リポジトリのプルリクエストのテスター管理 |


### x gt repo pr set

リポジトリのレビュアーとテスターを設定


- **使用例**:

リポジトリ &lt;owner/repo&gt; のレビュアーとテスターとして x-foo と x-bar を設定します

```sh
x gt repo pr set --repo <owner/repo> --assignees "x-foo,x-bar" --testers "x-foo,x-bar"
```

- **使用方法**:

```sh
x gt repo pr set [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | レビュアーのユーザー名リスト |
| `--testers` &lt;userlist(separator ,)&gt; | テスターのユーザー名リスト |
| `--assignees_number` &lt;num&gt; | レビュアーの人数 |
| `--testers_number` &lt;num&gt; | テスターの人数 |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo pr ls

プルリクエストを一覧表示


- **使用方法**:

```sh
x gt repo pr ls [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--state` &lt;open,merged,closed,all&gt; | プルリクエストの状態 |
| `--head` &lt;branch&gt; | ソースブランチ |
| `--base` &lt;branch&gt; | 対象ブランチ |
| `--since` &lt;ISO 8601&gt; | 更新日の起点 |
| `--sort` &lt;created,updated...&gt; | 並べ替え方法 |
| `--direction` &lt;desc,asc&gt; | 並べ替え方向 |
| `--milestone_number` &lt;id&gt; | マイルストーン ID |
| `--labels` &lt;labels(separator ,)&gt; | ラベルで絞り込み |
| `--page` &lt;num&gt; | 対象ページ |
| `--per_page` &lt;num&gt; | 1 ページあたりのデータ数 |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo pr create

プルリクエストを作成


- **使用方法**:

```sh
x gt repo pr create [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--title` &lt;title&gt; | プルリクエストのタイトル |
| `--head` &lt;branch&gt; | ソースブランチ |
| `--base` &lt;branch&gt; | 対象ブランチ |
| `--body` &lt;content&gt; | プルリクエストの内容 |
| `--milestone_number` &lt;id&gt; | マイルストーン ID |
| `--labels` &lt;labels(separator ,)&gt; | ラベル |
| `--issue` &lt;issue_id&gt; | 関連イシューの ID |
| `--assignees` &lt;userlist(separator ,)&gt; | レビュアーのユーザー名リスト |
| `--testers` &lt;userlist(separator ,)&gt; | テスターのユーザー名リスト |
| `--assignees_number` &lt;num&gt; | レビュアーの人数 |
| `--testers_number` &lt;num&gt; | テスターの人数 |
| `--close_related_issue` | マージ後に関連イシューをクローズ |
| `--prune_source_branch` | マージ後にソースブランチを削除 |
| `--draft` | PR を下書きに設定 |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo pr edit

プルリクエストを変更


- **使用方法**:

```sh
x gt repo pr edit|ed [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--state` &lt;open,closed&gt; | PR の状態 |
| `--title` &lt;title&gt; | プルリクエストのタイトル |
| `--body` &lt;content&gt; | プルリクエストの内容 |
| `--milestone_number` &lt;id&gt; | マイルストーン ID |
| `--labels` &lt;labels(separator ,)&gt; | ラベル |
| `--assignees_number` &lt;num&gt; | レビュアーの人数 |
| `--testers_number` &lt;num&gt; | テスターの人数 |
| `--draft` | PR を下書きに設定 |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo pr info

プルリクエストの情報を表示


- **使用方法**:

```sh
x gt repo pr info [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo pr log

プルリクエストのログを一覧表示


- **使用方法**:

```sh
x gt repo pr log [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--sort` &lt;desc,asc...&gt; | 並べ替え方法 |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo pr commit

プルリクエストのコミットメッセージを一覧表示


- **使用方法**:

```sh
x gt repo pr commit [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | 生の JSON データを出力 |
| `--csv` | csv データを出力 |
| `--yml` | yml データを出力 |


### x gt repo pr web

プルリクエストをブラウザで開く


- **使用方法**:

```sh
x gt repo pr web [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x gt repo pr merge

プルリクエストをマージ


- **使用方法**:

```sh
x gt repo pr merge [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--merge_method` &lt;merge,squash,rebase&gt; | マージ方式 |
| `--title` &lt;merge_title&gt; | マージタイトル |
| `--description` &lt;desc&gt; | マージ説明 |
| `--prune_source_branch` | ソースブランチを削除 |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo pr assign

リポジトリのプルリクエストのレビュアー管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gt repo pr assign add](#x-gt-repo-pr-assign-add) | レビュアーを追加 |
| [x gt repo pr assign rm](#x-gt-repo-pr-assign-rm) | レビュアーを削除 |
| [x gt repo pr assign reset](#x-gt-repo-pr-assign-reset) | レビュアーをリセット |
| [x gt repo pr assign review](#x-gt-repo-pr-assign-review) | レビュアーの承認を処理 |


### x gt repo pr assign add

レビュアーを追加


- **使用方法**:

```sh
x gt repo pr assign add [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | レビュアーのユーザー名リスト |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo pr assign rm

レビュアーを削除


- **使用方法**:

```sh
x gt repo pr assign rm [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | レビュアーのユーザー名リスト |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo pr assign reset

レビュアーをリセット


- **使用方法**:

```sh
x gt repo pr assign reset [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--reset_all` | すべてのレビュアーをリセット |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo pr assign review

レビュアーの承認を処理


- **使用方法**:

```sh
x gt repo pr assign review [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--force` | 強制 |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo pr tester

リポジトリのプルリクエストのテスター管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gt repo pr tester add](#x-gt-repo-pr-tester-add) | テスターを追加 |
| [x gt repo pr tester rm](#x-gt-repo-pr-tester-rm) | テスターを削除 |
| [x gt repo pr tester reset](#x-gt-repo-pr-tester-reset) | テスターをリセット |
| [x gt repo pr tester test](#x-gt-repo-pr-tester-test) | テストの承認を処理 |


### x gt repo pr tester add

テスターを追加


- **使用方法**:

```sh
x gt repo pr tester add [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--testers` &lt;userlist(separator ,)&gt; | テスターのユーザー名リスト |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo pr tester rm

テスターを削除


- **使用方法**:

```sh
x gt repo pr tester rm [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--testers` &lt;userlist(separator ,)&gt; | テスターのユーザー名リスト |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo pr tester reset

テスターをリセット


- **使用方法**:

```sh
x gt repo pr tester reset [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--reset_all` | すべてのテスターをリセット |
| `--json`, `-j` | 生の JSON データを出力 |


### x gt repo pr tester test

テストの承認を処理


- **使用方法**:

```sh
x gt repo pr tester test [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--force` | 強制 |
| `--json`, `-j` | 生の JSON データを出力 |
