---
url: /ja/mod/rfc/ls.md
---
# x rfc ls

すべての RFC ドキュメントを一覧する


::: tip
grep/awk/jq に渡しますか？ デフォルト出力は TSV です
:::

::: tip
解析のため Excel/pandas に取り込む場合は --csv で CSV を取得する
:::

::: tip
tty で対話的に閲覧しますか？ フラグを省略するだけで、TUI が tty の既定値になります
:::


## 使用例

Excel/pandas での取り込み用に CSV を出力する

```sh
x rfc ls --csv
```

tty で閲覧するための対話的 TUI を開く

```sh
x rfc ls --app
```

## 使用方法

```sh
x rfc ls [FLAGS]
```

## フラグ

| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--csv` | CSV として出力する（表計算ソフトや pandas への取り込み用） |
| `--tsv` | TSV として出力する — パイプ時の既定形式。明示できるよう残しています |
| `--app` | 対話的な TUI を開く（tty では既定でも） |
