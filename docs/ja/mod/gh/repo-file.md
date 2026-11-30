---
url: /ja/mod/gh/repo-file.md
---
# x gh repo file

リポジトリの共同作業者管理

## 使用例

リポジトリのルートディレクトリのコンテンツを一覧表示する

```sh
x gh repo file ls --repo <owner/repo>
```

リポジトリの指定ディレクトリ &lt;dir&gt; のコンテンツを一覧表示する

```sh
x gh repo file ls --repo <owner/repo> <dir>
```

ローカルファイル &lt;base_file_path&gt; を github リポジトリ &lt;owner/repo&gt; のデフォルトブランチの &lt;target_file_path&gt; にアップロードする

```sh
x gh repo file upload --repo <owner/repo> --message <commit> --file <base_file_path> <target_file_path>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gh repo file ls](#x-gh-repo-file-ls) | リポジトリのディレクトリのコンテンツを一覧表示する |
| [x gh repo file tree](#x-gh-repo-file-tree) | リポジトリのディレクトリのツリーを表示する |
| [x gh repo file upload](#x-gh-repo-file-upload) | リポジトリにファイルをアップロードする |
| [x gh repo file download](#x-gh-repo-file-download) | リポジトリからファイルをダウンロードする |


### x gh repo file ls

リポジトリのディレクトリのコンテンツを一覧表示する



::: tip
すべてのファイルを一覧表示するには `x gh repo file tree` コマンドを使用できます
:::


- **使用方法**:

```sh
x gh repo file ls <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リポジトリのディレクトリパス。デフォルトはルートパスです |


### x gh repo file tree

リポジトリのディレクトリのツリーを表示する



::: tip
再帰パラメータを使用する場合、ツリー配列の上限は 100,000 件、最大サイズは 7 MB です。
:::


- **使用方法**:

```sh
x gh repo file tree <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 対象ツリーの SHA。デフォルトはリポジトリのルートパスです |


### x gh repo file upload

リポジトリにファイルをアップロードする


- **使用例**:

ローカルファイル &lt;base_file_path&gt; を github リポジトリ &lt;owner/repo&gt; のデフォルトブランチの &lt;target_file_path&gt; にアップロードする

```sh
x gh repo file upload --repo <owner/repo> --message <commit> --file <base_file_path> <target_file_path>
```

- **使用方法**:

```sh
x gh repo file upload <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アップロード先リポジトリのパス |


### x gh repo file download

リポジトリからファイルをダウンロードする


- **使用方法**:

```sh
x gh repo file download <#1> <#2>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リポジトリ内の対象ファイルパス |
| `#2` | 指定したローカルファイルパスにダウンロードします。(省略時はカレントディレクトリ) |
