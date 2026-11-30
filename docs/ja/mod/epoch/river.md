---
url: /ja/mod/epoch/river.md
---
# x epoch river

時の流れの中のいくつかの座標

## 使用例

例: 参照年とその epoch 値を出力（パイプ時は TSV、tty では自動整列）

```sh
x epoch river
```

例: column にパイプして表にする（--tsv は -s $'\t' と同じ）

```sh
x epoch river | x column -t --tsv
```

## 使用方法

```sh
x epoch river
```