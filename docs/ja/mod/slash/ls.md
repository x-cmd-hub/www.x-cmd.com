---
url: /ja/mod/slash/ls.md
---
# x slash ls

登録済みの slash command をすべて一覧表示する

## 使用例

すべての slash command を一覧表示する

```sh
x slash ls
```

TSV 形式で出力する

```sh
x slash ls --tsv
```

コマンド名のみを出力する

```sh
x slash ls --word
```

## 使用方法

```sh
x slash ls [FLAGS]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--tsv` | TSV 形式で出力する |
| `--app` | 対話型アプリインターフェースを使用する |
| `--word` | コマンド名のみを出力する |
| `--advise` | コマンド補完のために name:desc 形式で出力する |
