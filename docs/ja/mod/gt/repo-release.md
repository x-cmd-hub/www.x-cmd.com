---
url: /ja/mod/gt/repo-release.md
---
# x gt repo release

リポジトリのリリース管理

## 使用例

x-cmd/x-cmd リポジトリのすべての公開バージョンを一覧表示

```sh
x gt repo release ls -r x-cmd/x-cmd
```

x-cmd/x-cmd の main ブランチに v1.1.0 を説明 '# v1.1.0' でリリース作成

```sh
x gt repo release create --repo x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

ファイルを x-cmd/x-cmd リポジトリのリリースに添付としてアップロード

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

x-cmd/x-cmd リポジトリのリリースのすべての添付ファイルを一覧表示

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gt repo release ls](#x-gt-repo-release-ls) | リポジトリのリリースを一覧表示する |
| [x gt repo release create](#x-gt-repo-release-create) | リポジトリのリリースを作成する |
| [x gt repo release info](#x-gt-repo-release-info) | リポジトリの詳細情報を表示する |
| [x gt repo release edit](#x-gt-repo-release-edit) | リリース情報を更新する |
| [x gt repo release rm](#x-gt-repo-release-rm) | リポジトリのリリースを削除する |
| [x gt repo release latest](#x-gt-repo-release-latest) | 最新リリースを表示する |
| [x gt repo release attachment](#x-gt-repo-release-attachment) | リポジトリのリリース添付ファイルの管理 |


### x gt repo release ls

リポジトリのリリースを一覧表示する


- **使用例**:

x-cmd/x-cmd リポジトリのすべての公開バージョンを一覧表示する

```sh
x gt repo release ls -r x-cmd/x-cmd
```

- **使用方法**:

```sh
x gt repo release ls
```

### x gt repo release create

リポジトリのリリースを作成する


- **使用例**:

x-cmd/x-cmd の main ブランチに、名前 v1.1.0、説明 '# v1.1.0' のリリースを作成する

```sh
x gt repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **使用方法**:

```sh
x gt repo release create
```

### x gt repo release info

リポジトリの詳細情報を表示する


- **使用例**:

x-cmd/x-cmd リポジトリの ID が &lt;release_id&gt; のリリースの情報を表示する

```sh
x gt repo release info -r x-cmd/x-cmd <release_id>
```

- **使用方法**:

```sh
x gt repo release info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リリースID（`x gt repo release ls` で取得） |


### x gt repo release edit

リリース情報を更新する


- **使用例**:

ID が &lt;release_id&gt; のリリースをプレリリースとして編集する

```sh
x gt repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **使用方法**:

```sh
x gt repo release edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リリースID（`x gt repo release ls` で取得） |


### x gt repo release rm

リポジトリのリリースを削除する


- **使用例**:

x-cmd/x-cmd リポジトリの ID が &lt;release_id&gt; のリリースを削除する

```sh
x gt repo release rm -r x-cmd/x-cmd <release_id>
```

- **使用方法**:

```sh
x gt repo release rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リリースID（`x gt repo release ls` で取得） |


### x gt repo release latest

最新リリースを表示する


- **使用例**:

x-cmd/x-cmd の最新リリースを表示する

```sh
x gt repo release latest -r x-cmd/x-cmd
```

- **使用方法**:

```sh
x gt repo release latest
```

### x gt repo release attachment

リポジトリのリリース添付ファイルの管理


- **使用例**:

&lt;file_path&gt; を x-cmd/x-cmd リポジトリのリリース &lt;release_id&gt; の添付ファイルとしてアップロードする

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

x-cmd/x-cmd リポジトリのリリース &lt;release_id&gt; のすべての添付ファイルを一覧表示する

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

x-cmd/x-cmd リポジトリのリリース &lt;release_id&gt; から添付ファイル &lt;attachment_id&gt; を削除する

```sh
x gt repo release attachment rm --repo x-cmd/x-cmd --release_id <release_id> -y <attachment_id>
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gt repo release attachment ls](#x-gt-repo-release-attachment-ls) | リリース添付ファイルを一覧表示する |
| [x gt repo release attachment info](#x-gt-repo-release-attachment-info) | リリース添付ファイルの情報を取得する |
| [x gt repo release attachment upload](#x-gt-repo-release-attachment-upload) | ファイルをリリース添付としてアップロードする |
| [x gt repo release attachment download](#x-gt-repo-release-attachment-download) | リリース添付ファイルをダウンロードする |
| [x gt repo release attachment rm](#x-gt-repo-release-attachment-rm) | リリース添付ファイルを削除する |


### x gt repo release attachment ls

リリース添付ファイルを一覧表示する


- **使用例**:

x-cmd/x-cmd リポジトリのリリース &lt;release_id&gt; のすべての添付ファイルを一覧表示する

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id>
```

リリース &lt;release_id&gt; の添付ファイル一覧を生の JSON で出力する

```sh
x gt repo release attachment ls --repo x-cmd/x-cmd --release_id <release_id> --json
```

- **使用方法**:

```sh
x gt repo release attachment|asset ls
```

### x gt repo release attachment info

リリース添付ファイルの情報を取得する


- **使用例**:

x-cmd/x-cmd リポジトリのリリース &lt;release_id&gt; にある添付ファイル &lt;attachment_id&gt; の情報を表示する

```sh
x gt repo release attachment info --repo x-cmd/x-cmd --release_id <release_id> <attachment_id>
```

- **使用方法**:

```sh
x gt repo release attachment|asset info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リリース添付ファイルID（`x gt repo release attachment ls` で取得） |


### x gt repo release attachment upload

ファイルをリリース添付としてアップロードする



::: tip
&lt;file_path&gt; に `-` を渡すと標準入力からファイルを読み込みます。添付ファイル名は既定でパス引数のファイル名になります。
:::


- **使用例**:

&lt;file_path&gt; を x-cmd/x-cmd リポジトリのリリース &lt;release_id&gt; の添付ファイルとしてアップロードする

```sh
x gt repo release attachment upload --repo x-cmd/x-cmd --release_id <release_id> <file_path>
```

- **使用方法**:

```sh
x gt repo release attachment|asset upload <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アップロードする添付ファイルのパス。標準入力から読むには `-` を使用します |


### x gt repo release attachment download

リリース添付ファイルをダウンロードする


- **使用例**:

x-cmd/x-cmd リポジトリのリリース &lt;release_id&gt; から添付ファイル &lt;attachment_id&gt; を現在のディレクトリにダウンロードする

```sh
x gt repo release attachment download --repo x-cmd/x-cmd --release_id <release_id> <attachment_id>
```

x-cmd/x-cmd リポジトリのリリース &lt;release_id&gt; から添付ファイル &lt;attachment_id&gt; を ./dist ディレクトリにダウンロードする

```sh
x gt repo release attachment download --repo x-cmd/x-cmd --release_id <release_id> --dir ./dist <attachment_id>
```

- **使用方法**:

```sh
x gt repo release attachment|asset download <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リリース添付ファイルID（`x gt repo release attachment ls` で取得） |


### x gt repo release attachment rm

リリース添付ファイルを削除する


- **使用例**:

x-cmd/x-cmd リポジトリのリリース &lt;release_id&gt; から添付ファイル &lt;attachment_id&gt; を削除する

```sh
x gt repo release attachment rm --repo x-cmd/x-cmd --release_id <release_id> -y <attachment_id>
```

- **使用方法**:

```sh
x gt repo release attachment|asset rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リリース添付ファイルID（`x gt repo release attachment ls` で取得） |
