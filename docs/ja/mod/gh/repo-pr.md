---
url: /ja/mod/gh/repo-pr.md
---
# x gh repo pr

リポジトリのプルリクエスト管理

## 使用例

&lt;owner/repo&gt; の状態がオープンの PR を一覧表示する

```sh
x gh repo pr ls --repo <owner/repo>
```

&lt;owner/repo&gt; の PR &lt;pr_number&gt; を squash マージする

```sh
x gh repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gh repo pr ls](#x-gh-repo-pr-ls) | プルリクエストを一覧表示する |
| [x gh repo pr merge](#x-gh-repo-pr-merge) | プルリクエストをマージする |
| [x gh repo pr create](#x-gh-repo-pr-create) | プルリクエストを作成する |
| [x gh repo pr edit](#x-gh-repo-pr-edit) | プルリクエストを編集する |
| [x gh repo pr info](#x-gh-repo-pr-info) | プルリクエストの情報を表示する |


### x gh repo pr ls

プルリクエストを一覧表示する


- **使用例**:

状態がオープンのプルリクエストを一覧表示する

```sh
x gh repo pr ls --repo <owner/repo>
```

- **使用方法**:

```sh
x gh repo pr ls
```

### x gh repo pr merge

プルリクエストをマージする


- **使用例**:

&lt;owner/repo&gt; の PR &lt;pr_number&gt; を squash マージする

```sh
x gh repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **使用方法**:

```sh
x gh repo pr merge <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


### x gh repo pr create

プルリクエストを作成する


- **使用方法**:

```sh
x gh repo pr create
```

### x gh repo pr edit

プルリクエストを編集する


- **使用方法**:

```sh
x gh repo pr edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |


### x gh repo pr info

プルリクエストの情報を表示する


- **使用方法**:

```sh
x gh repo pr info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | PR 番号 |
