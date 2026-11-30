---
url: /ja/mod/gh/repo-release.md
---
# x gh repo release

リポジトリのリリース管理

## 使用例

x-cmd/x-cmd リポジトリのすべての公開バージョンを一覧表示する

```sh
x gh repo release ls -r x-cmd/x-cmd
```

v0.0.1 タグのリリースを作成する

```sh
x gh repo release create -r x-cmd/x-cmd --tag v0.0.1
```

ファイル &lt;file_path&gt; を &lt;owner/repo&gt; リポジトリのリリース &lt;releaese_id&gt; の添付ファイルとしてアップロードする

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gh repo release ls](#x-gh-repo-release-ls) | リポジトリのリリースを一覧表示する |
| [x gh repo release create](#x-gh-repo-release-create) | リポジトリのリリースを作成する |
| [x gh repo release edit](#x-gh-repo-release-edit) | リリース情報を更新する |
| [x gh repo release info](#x-gh-repo-release-info) | リリースの詳細情報を表示する |
| [x gh repo release latest](#x-gh-repo-release-latest) | 最新リリースを表示する |
| [x gh repo release rm](#x-gh-repo-release-rm) | リポジトリのリリースを削除する |
| [x gh repo release attachment](#x-gh-repo-release-attachment) | リリースの添付ファイル管理 |


### x gh repo release ls

リポジトリのリリースを一覧表示する


- **使用例**:

x-cmd/x-cmd リポジトリのすべての公開バージョンを一覧表示する

```sh
x gh repo release ls -r x-cmd/x-cmd
```

- **使用方法**:

```sh
x gh repo release ls
```

### x gh repo release create

リポジトリのリリースを作成する


- **使用例**:

v0.0.1 タグのリリースを作成する

```sh
x gh repo release create -r x-cmd/x-cmd --tag v0.0.1
```

x-cmd/x-cmd の main ブランチに、名前を v1.1.0、説明を '# v1.1.0' としてリリースを作成する

```sh
x gh repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **使用方法**:

```sh
x gh repo release create
```

### x gh repo release edit

リリース情報を更新する


- **使用例**:

ID が &lt;release_id&gt; のリリースをプレリリースとして編集する

```sh
x gh repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **使用方法**:

```sh
x gh repo release edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リリースID (`x gh repo release ls` で取得) |


### x gh repo release info

リリースの詳細情報を表示する


- **使用例**:

x-cmd/x-cmd リポジトリの ID が &lt;release_id&gt; のリリースの情報を表示する

```sh
x gh repo release info -r x-cmd/x-cmd <release_id>
```

- **使用方法**:

```sh
x gh repo release info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リリース ID (`x gh repo release ls` で取得) |


### x gh repo release latest

最新リリースを表示する


- **使用例**:

x-cmd/x-cmd の最新リリースを表示する

```sh
x gh repo release latest -r x-cmd/x-cmd
```

- **使用方法**:

```sh
x gh repo release latest
```

### x gh repo release rm

リポジトリのリリースを削除する


- **使用例**:

x-cmd/x-cmd リポジトリの ID が &lt;release_id&gt; のリリースを削除する

```sh
x gh repo release rm -r x-cmd/x-cmd <release_id>
```

- **使用方法**:

```sh
x gh repo release rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リリース ID (`x gh repo release ls` で取得) |


### x gh repo release attachment

リリースの添付ファイル管理


- **使用例**:

&lt;owner/repo&gt; リポジトリの ID が &lt;releaese_id&gt; のリリースにあるすべての添付リソースを一覧表示する

```sh
x gh repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

&lt;owner/repo&gt; リポジトリの &lt;releaese_id&gt; リリースの添付ファイルとして &lt;file_path&gt; をアップロードする

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

&lt;owner/repo&gt; リポジトリの ID が &lt;release_id&gt; のリリースからすべての添付ファイルをダウンロードする

```sh
x gh repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gh repo release attachment ls](#x-gh-repo-release-attachment-ls) | リリースの添付ファイルを一覧表示する |
| [x gh repo release attachment info](#x-gh-repo-release-attachment-info) | リリースの添付ファイルの情報を取得する |
| [x gh repo release attachment upload](#x-gh-repo-release-attachment-upload) | リリースの添付ファイルをアップロードする |
| [x gh repo release attachment edit](#x-gh-repo-release-attachment-edit) | リリースの添付ファイル情報を編集する |
| [x gh repo release attachment rm](#x-gh-repo-release-attachment-rm) | リリースの添付ファイルを削除する |
| [x gh repo release attachment download](#x-gh-repo-release-attachment-download) | 指定したリリースの添付ファイルをダウンロードする |
| [x gh repo release attachment downloadall](#x-gh-repo-release-attachment-downloadall) | 指定したリリースのすべての添付ファイルをダウンロードする |


### x gh repo release attachment ls

リリースの添付ファイルを一覧表示する


- **使用例**:

&lt;owner/repo&gt; リポジトリの ID が &lt;releaese_id&gt; のリリースにあるすべての添付リソースを一覧表示する

```sh
x gh repo release attachment ls --repo <owner/repo> --release_id <releaese_id>
```

- **使用方法**:

```sh
x gh repo release attachment|asset ls
```

### x gh repo release attachment info

リリースの添付ファイルの情報を取得する


- **使用例**:

&lt;owner/repo&gt; リポジトリの ID が &lt;attachment_id&gt; の添付リソースの情報を表示する

```sh
x gh repo release attachment info --repo <owner/repo> <attachment_id>
```

- **使用方法**:

```sh
x gh repo release attachment|asset info <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 添付ファイル ID (`x gh repo release attachment ls` で取得) |


### x gh repo release attachment upload

リリースの添付ファイルをアップロードする


- **使用例**:

&lt;owner/repo&gt; リポジトリの &lt;releaese_id&gt; リリースの添付ファイルとして &lt;file_path&gt; をアップロードする

```sh
x gh repo release attachment upload --repo <owner/repo> --release_id <releaese_id> <file_path>
```

- **使用方法**:

```sh
x gh repo release attachment|asset upload <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アップロードする添付ファイルのパス、stdin '-' |


### x gh repo release attachment edit

リリースの添付ファイル情報を編集する


- **使用例**:

&lt;owner/repo&gt; リポジトリの添付ファイルの名前を変更する

```sh
x gh repo release attachment edit --repo <owner/repo> --name <file_name> <attachment_id>
```

- **使用方法**:

```sh
x gh repo release attachment|asset edit|ed <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 添付ファイル ID (`x gh repo release attachment ls` で取得) |


### x gh repo release attachment rm

リリースの添付ファイルを削除する


- **使用例**:

&lt;owner/repo&gt; リポジトリの ID が &lt;attachment_id&gt; の添付リソースを削除する

```sh
x gh repo release attachment rm --repo <owner/repo> <attachment_id>
```

- **使用方法**:

```sh
x gh repo release attachment|asset rm <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 添付ファイル ID (`x gh repo release attachment ls` で取得) |


### x gh repo release attachment download

指定したリリースの添付ファイルをダウンロードする


- **使用例**:

&lt;owner/repo&gt; リポジトリの ID が &lt;attachment_id&gt; の添付リソースをダウンロードする

```sh
x gh repo release attachment download --repo <owner/repo> <attachment_id>
```

- **使用方法**:

```sh
x gh repo release attachment|asset download <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 添付ファイル ID (`x gh repo release attachment ls` で取得) |


### x gh repo release attachment downloadall

指定したリリースのすべての添付ファイルをダウンロードする


- **使用例**:

&lt;owner/repo&gt; リポジトリの ID が &lt;release_id&gt; のリリースからすべての添付ファイルをダウンロードする

```sh
x gh repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **使用方法**:

```sh
x gh repo release attachment|asset downloadall <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リリース ID |
