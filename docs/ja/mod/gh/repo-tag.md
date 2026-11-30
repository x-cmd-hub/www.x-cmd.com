---
url: /ja/mod/gh/repo-tag.md
---
# x gh repo tag

リポジトリのタグ管理

## 使用例

リモートリポジトリ &lt;owner/repo&gt; の &lt;commit_sha&gt; に v0.0.1 タグを作成する

```sh
x gh repo tag create --repo <owner/repo> --object <commit_sha> --message <message> --name <username> --email <email> v0.0.1
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gh repo tag ls](#x-gh-repo-tag-ls) | リポジトリのタグ一覧を表示する |
| [x gh repo tag info](#x-gh-repo-tag-info) | タグの詳細情報を表示する |
| [x gh repo tag ref](#x-gh-repo-tag-ref) | タグの参照情報を表示する |
| [x gh repo tag create](#x-gh-repo-tag-create) | リポジトリタグを作成する |
| [x gh repo tag rm](#x-gh-repo-tag-rm) | リポジトリタグを削除する |


### x gh repo tag ls

リポジトリのタグ一覧を表示する


- **使用方法**:

```sh
x gh repo tag ls
```

### x gh repo tag info

タグの詳細情報を表示する


- **使用方法**:

```sh
x gh repo tag info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | タグ名 (例: (v0.0.1))、または .sha=&lt;tag_sha&gt; |


### x gh repo tag ref

タグの参照情報を表示する


- **使用方法**:

```sh
x gh repo tag ref <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | タグ名 (例: (v0.0.1)) |


### x gh repo tag create

リポジトリタグを作成する



::: tip
`--object` は通常、指定したブランチの最新コミットで作成されます。ブランチの &lt;commit_sha&gt; は `x gh repo branch ...` から取得できます
:::


- **使用例**:

リモートリポジトリ &lt;owner/repo&gt; の &lt;commit_sha&gt; を基に v0.0.1 タグを作成する

```sh
x gh repo tag create --repo <owner/repo> --object <commit_sha> --message <message> --name <username> --email <email> v0.0.1
```

- **使用方法**:

```sh
x gh repo tag create <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | タグ名 (例: (v0.0.1)) |


### x gh repo tag rm

リポジトリタグを削除する


- **使用方法**:

```sh
x gh repo tag rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | タグ名 (例: (v0.0.1)) |
