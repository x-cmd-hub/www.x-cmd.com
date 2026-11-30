---
url: /ja/mod/gl/repo-label.md
---
# x gl repo label

リポジトリのラベル管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gl repo label ls](#x-gl-repo-label-ls) | リポジトリのラベルを一覧表示する |
| [x gl repo label create](#x-gl-repo-label-create) | リポジトリのラベルを作成する |
| [x gl repo label get](#x-gl-repo-label-get) | 単一のラベルを取得する |
| [x gl repo label rm](#x-gl-repo-label-rm) | ラベルを削除する |


### x gl repo label ls

リポジトリのラベルを一覧表示する


- **使用方法**:

```sh
x gl repo label ls [OPTIONS] [FLAGS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--with_counts` |  | イシューとマージリクエストの件数を含めるかどうか |
| `--include_ancestor_groups` |  | 検索条件に一致するラベルの一覧を返す |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--search` | ラベルを絞り込むキーワード |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo label create

リポジトリのラベルを作成する


- **使用方法**:

```sh
x gl repo label create [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | ラベルの名前 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--color` | ラベルDfの色。先頭の # 記号付き 6 桁の 16 進数表記 |
| `--description` | ラベルの説明 |
| `--priority` | ラベルの優先度。0 以上である必要があります。優先度を削除する場合は null |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo label get

単一のラベルを取得する


- **使用方法**:

```sh
x gl repo label get [OPTIONS] [FLAGS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--include_ancestor_groups` |  | 検索条件に一致するラベルの一覧を返す |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--label_id` | プロジェクトラベルの ID またはタイトル |
| `--json`, `-j` | 生の JSON データを出力する |


### x gl repo label rm

ラベルを削除する


- **使用方法**:

```sh
x gl repo label rm [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; または .id=&lt;repo_id&gt; |
| `--label_id` | プロジェクトラベルの ID またはタイトル |
| `--yes`, `-y` | 削除確認プロンプトを無視する |
