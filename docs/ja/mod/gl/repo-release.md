---
url: /ja/mod/gl/repo-release.md
---
# x gl repo release

リポジトリのリリース管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gl repo release ls](#x-gl-repo-release-ls) | リポジトリのリリースを一覧表示する |
| [x gl repo release create](#x-gl-repo-release-create) | リポジトリのリリースを作成する |
| [x gl repo release info](#x-gl-repo-release-info) | リポジトリの詳細情報を表示する |
| [x gl repo release edit](#x-gl-repo-release-edit) | リリース情報を編集する |
| [x gl repo release rm](#x-gl-repo-release-rm) | リポジトリのリリースを削除する |
| [x gl repo release attachment](#x-gl-repo-release-attachment) | リリースのアタッチメント管理 |


### x gl repo release ls

リポジトリのリリースを一覧表示する


- **使用方法**:

```sh
x gl repo release ls [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo release create

リポジトリのリリースを作成する


- **使用例**:

&lt;owner/repo&gt; リリース v1.0.0 を作成する元となるタグ

```sh
x gl repo release create --repo <owner/repo> v1.0.0
```

- **使用方法**:

```sh
x gl repo release create [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リリースを作成する元となるタグ |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--ref` | コミットの SHA、別のタグ名、またはブランチ名を指定できます |
| `--name` &lt;relese_name&gt; | リリース名 (デフォルト tag_name) |
| `--description` &lt;relese_desc(support markdown)&gt; | リリースの説明 |
| `--milestones` &lt;str&gt; | リリースに関連付けられる各マイルストーンのタイトル |
| `--assets_links` &lt;JSON str (stdin -)&gt; | プリセットされたアセットリンクの json オブジェクト |
| `--released_at` &lt;ISO 8601&gt; | リリースの準備ができた日（デフォルトは現在の時刻） |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo release info

リポジトリの詳細情報を表示する


- **使用方法**:

```sh
x gl repo release info [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リリースに関連付けられた Git タグ |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--include_html_description` | true の場合、レスポンスにリリース説明の Markdown を HTML レンダリングしたものが含まれます |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo release edit

リリース情報を編集する


- **使用方法**:

```sh
x gl repo release edit|ed [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リリースに関連付けられた Git タグ |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--name` | リリース名 |
| `--description` | リリースの説明。Markdown を使用できます |
| `--milestones` | リリースに関連付ける各マイルストーンのタイトル |
| `--released_at` | リリースの準備ができた日 |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo release rm

リポジトリのリリースを削除する


- **使用方法**:

```sh
x gl repo release rm [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リリースに関連付けられた Git タグ |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--yes`, `-y` | 削除確認プロンプトを無視する |


### x gl repo release attachment

リリースのアタッチメント管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gl repo release attachment ls](#x-gl-repo-release-attachment-ls) | リポジトリリリースのアタッチメントリンクを一覧表示する |
| [x gl repo release attachment info](#x-gl-repo-release-attachment-info) | リリースのアタッチメントの詳細情報を表示する |
| [x gl repo release attachment create](#x-gl-repo-release-attachment-create) | リポジトリリリースのリンクを作成する |
| [x gl repo release attachment edit](#x-gl-repo-release-attachment-edit) | リポジトリリリースのアタッチメントリンク情報を編集する |
| [x gl repo release attachment rm](#x-gl-repo-release-attachment-rm) | リポジトリリリースのアタッチメントリンクを削除する |
| [x gl repo release attachment upload](#x-gl-repo-release-attachment-upload) | ファイルをアセットとしてアップロードし、リリースのアセットリンクを作成する |


### x gl repo release attachment ls

リポジトリリリースのアタッチメントリンクを一覧表示する


- **使用方法**:

```sh
x gl repo release attachment|asset ls [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--tag_name` | リリースに関連付けられた Git タグ |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo release attachment info

リリースのアタッチメントの詳細情報を表示する


- **使用方法**:

```sh
x gl repo release attachment|asset info [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リンクの ID |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--tag_name` | リリースに関連付けられた Git タグ |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo release attachment create

リポジトリリリースのリンクを作成する


- **使用方法**:

```sh
x gl repo release attachment|asset create [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--tag_name` | リリースに関連付けられた Git タグ |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--name` | リンク名。リンク名はリリース内で一意である必要があります |
| `--url` | リンクの URL |
| `--filepath` | アセットへの直接リンク用の任意パス |
| `--link_type` | リンクの種類 |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo release attachment edit

リポジトリリリースのアタッチメントリンク情報を編集する


- **使用方法**:

```sh
x gl repo release attachment|asset edit|ed [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リンクの ID |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--tag_name` | リリースに関連付けられた Git タグ |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--name` | リンク名。リンク名はリリース内で一意である必要があります |
| `--url` | リンクの URL |
| `--filepath` | アセットへの直接リンク用の任意パス |
| `--link_type` | リンクの種類 |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo release attachment rm

リポジトリリリースのアタッチメントリンクを削除する


- **使用方法**:

```sh
x gl repo release attachment|asset rm [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | リンクの ID |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--tag_name` | リリースに関連付けられた Git タグ |
| `--yes`, `-y` | 削除確認プロンプトを無視する |


### x gl repo release attachment upload

ファイルをアセットとしてアップロードし、リリースのアセットリンクを作成する


- **使用例**:

&lt;file_path&gt; ファイルを &lt;owner/repo&gt; リポジトリの &lt;tag&gt; リリースタグのアタッチメントとしてアップロードする

```sh
x gl repo release attachment upload --repo|-r <owner/repo> --tag_name <tag> <file_path>
```

- **使用方法**:

```sh
x gl repo release attachment|asset upload [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | アップロードする添付ファイルのパス (stdin -) |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--tag_name` &lt;tag&gt; | リリースに関連付けられた Git タグ |
| `--name` &lt;link_name&gt; | アタッチメントリンクの名前（デフォルト: ファイル名） |
| `--filepath` &lt;path&gt; | アセットへの直接リンク用の任意パス。(デフォルト: /filename) |
| `--link_type` &lt;type&gt; | リンクの種類 |
