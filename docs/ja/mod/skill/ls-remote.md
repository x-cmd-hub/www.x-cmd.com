---
url: /ja/mod/skill/ls-remote.md
---
# x skill ls-remote

リモートリポジトリから利用可能なすべての skill を一覧表示


::: tip データソース: x-cmd モジュール (x-mod/*)、awesome skill リスト、GitHub リポジトリ (--github)。
データは 7 日ごとに自動更新されます。強制更新するには 'x skill update' を使用します。
:::


## 使用例

例: すべての skill を TSV 形式で一覧表示

```sh
x skill lr --tsv
```

例: GitHub リポジトリから skill を一覧表示

```sh
x skill lr --github https://github.com/google-gemini/gemini-skills
```

## 使用方法

```sh
x skill ls-remote|lr|ll [FLAGS] [SUB_COMMAND]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--csv` | CSV 形式で出力 |
| `--tsv` | TSV 形式で出力 |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x skill ls-remote --github](#x-skill-ls-remote-github) | GitHub リポジトリから skill を一覧表示 |


### x skill ls-remote --github

GitHub リポジトリから skill を一覧表示


- **使用方法**:

```sh
x skill ls-remote|lr|ll --github <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | GitHub リポジトリの URL |
