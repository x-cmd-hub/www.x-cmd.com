---
url: /ja/mod/gl/repo-mr.md
---
# x gl repo mr

リポジトリのマージリクエスト管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gl repo mr ls](#x-gl-repo-mr-ls) | リポジトリのマージリクエストを一覧表示する |
| [x gl repo mr create](#x-gl-repo-mr-create) | リポジトリのマージリクエストを作成する |
| [x gl repo mr edit](#x-gl-repo-mr-edit) | リポジトリのマージリクエストを編集する |
| [x gl repo mr merge](#x-gl-repo-mr-merge) | リポジトリのマージリクエストをマージする |
| [x gl repo mr rm](#x-gl-repo-mr-rm) | リポジトリのマージリクエストを削除する |
| [x gl repo mr info](#x-gl-repo-mr-info) | リポジトリのマージリクエストの情報を取得する |


### x gl repo mr ls

リポジトリのマージリクエストを一覧表示する


- **使用方法**:

```sh
x gl repo mr|pr ls
```

### x gl repo mr create

リポジトリのマージリクエストを作成する


- **使用例**:

&lt;owner/repo&gt; リポジトリで、ブランチ &lt;source_branch&gt; からブランチ &lt;target_branch&gt; にタイトル &lt;title&gt; のマージリクエストを作成する

```sh
x gl repo mr create --repo <owner/repo> --source_branch <source_branch> --target_branch <target_branch> --title <title>
```

- **使用方法**:

```sh
x gl repo mr|pr create
```

### x gl repo mr edit

リポジトリのマージリクエストを編集する


- **使用例**:

&lt;owner/repo&gt; リポジトリ内の id 16533 のマージリクエストのタイトルを編集する

```sh
x gl repo mr edit --repo <owner/repo> --title <title> 16533
```

- **使用方法**:

```sh
x gl repo mr|pr edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | マージリクエストの ID |


### x gl repo mr merge

リポジトリのマージリクエストをマージする


- **使用例**:

&lt;owner/repo&gt; リポジトリ内の id 16533 のマージリクエストをマージする

```sh
x gl repo mr merge --repo <owner/repo> 16533
```

- **使用方法**:

```sh
x gl repo mr|pr merge <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | マージリクエストの ID |


### x gl repo mr rm

リポジトリのマージリクエストを削除する


- **使用例**:

&lt;owner/repo&gt; リポジトリ内の id 16533 のマージリクエストを削除する

```sh
x gl repo mr rm --repo <owner/repo> 16533
```

- **使用方法**:

```sh
x gl repo mr|pr rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | マージリクエストの ID |


### x gl repo mr info

リポジトリのマージリクエストの情報を取得する


- **使用例**:

&lt;owner/repo&gt; リポジトリ内の id 16533 のマージリクエスト情報を取得する

```sh
x gl repo mr info --repo <owner/repo> 16533
```

- **使用方法**:

```sh
x gl repo mr|pr info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | マージリクエストの ID |
