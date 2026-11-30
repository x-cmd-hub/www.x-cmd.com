---
url: /ja/mod/gl/repo-tag.md
---
# x gl repo tag

リポジトリのタグ管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gl repo tag ls](#x-gl-repo-tag-ls) | リポジトリのタグを一覧表示する |
| [x gl repo tag info](#x-gl-repo-tag-info) | リポジトリのタグ情報を表示する |
| [x gl repo tag create](#x-gl-repo-tag-create) | リポジトリのタグを作成する |
| [x gl repo tag rm](#x-gl-repo-tag-rm) | リポジトリのタグを削除する |


### x gl repo tag ls

リポジトリのタグを一覧表示する


- **使用方法**:

```sh
x gl repo tag ls [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--order_by` | タグを名前または更新フィールドで並べた一覧を返す。デフォルトは updated |
| `--sort` | タグを昇順または降順で並べた一覧を返す。デフォルトは desc |
| `--include_html_description` | 検索条件に一致するタグの一覧を返す |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo tag info

リポジトリのタグ情報を表示する


- **使用方法**:

```sh
x gl repo tag info [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | タグ名 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo tag create

リポジトリのタグを作成する


- **使用方法**:

```sh
x gl repo tag create [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | タグ名 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--ref` | コミットの SHA、別のタグ名、またはブランチ名を使ってタグを作成する |
| `--message` | 注釈付きタグを作成します |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo tag rm

リポジトリのタグを削除する


- **使用方法**:

```sh
x gl repo tag rm [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | タグ名 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--yes`, `-y` | 削除確認プロンプトを無視する |
