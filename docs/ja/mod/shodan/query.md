---
url: /ja/mod/shodan/query.md
---
# x shodan query

クエリ検索

## 使用例

利用可能な検索クエリ条件の一覧

```sh
x shodan query ls
```

最も人気のタグを一覧表示

```sh
x shodan query tag
```

80 に関連するクエリを検索

```sh
x shodan query search 80
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x shodan query ls](#x-shodan-query-ls) | 利用可能な検索クエリ条件の一覧 |
| [x shodan query search](#x-shodan-query-search) | 保存された検索クエリのディレクトリを検索 |
| [x shodan query tag](#x-shodan-query-tag) | 最も人気のタグを一覧表示 |


### x shodan query ls

利用可能な検索クエリ条件の一覧


- **使用方法**:

```sh
x shodan query ls [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--json` | 生の JSON データを出力 |
| `--csv` | 生の CSV データを出力 |
| `--app` | インタラクティブ UI でデータを表示 |


### x shodan query search

保存された検索クエリのディレクトリを検索


- **使用方法**:

```sh
x shodan query search [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--json` | 生の JSON データを出力 |
| `--csv` | 生の CSV データを出力 |
| `--app` | インタラクティブ UI でデータを表示 |


### x shodan query tag

最も人気のタグを一覧表示


- **使用方法**:

```sh
x shodan query tag [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--json` | 生の JSON データを出力 |
| `--csv` | 生の CSV データを出力 |
| `--app` | インタラクティブ UI でデータを表示 |
