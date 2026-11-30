---
url: /ja/mod/gt/repo-tag.md
---
# x gt repo tag

リポジトリのタグ管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gt repo tag ls](#x-gt-repo-tag-ls) | リポジトリのタグを一覧表示 |
| [x gt repo tag create](#x-gt-repo-tag-create) | リポジトリのタグを作成 |


### x gt repo tag ls

リポジトリのタグを一覧表示


- **使用方法**:

```sh
x gt repo tag ls [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | 生の JSON データを出力 |
| `--csv` | csv データを出力 |
| `--yml` | yml データを出力 |


### x gt repo tag create

リポジトリのタグを作成


- **使用方法**:

```sh
x gt repo tag create [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 作成するタグ名 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--refs` &lt;branch_name&gt; | 開始地点のブランチ名 |
| `--message` &lt;tag_msg&gt; | タグメッセージ |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--json`, `-j` | 生の JSON データを出力 |
