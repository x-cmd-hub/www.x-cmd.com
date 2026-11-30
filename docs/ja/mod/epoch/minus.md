---
url: /ja/mod/epoch/minus.md
---
# x epoch minus

タイムスタンプの差分を計算。人間向けの出力は任意


::: tip
タスクはどれくらいかかりましたか？ 冒頭で `start=$(x epoch ms)`、末尾で `x epoch minus "$start"`。-H を付けると 1h30m 形式
:::

::: tip
2 つのタイムスタンプを比較？ `x epoch minus 1710000000 1700000000` で差分が直接得られます
:::


## 使用例

例: そのタイムスタンプから現在までの秒数

```sh
x epoch minus 1710000000
```

例: 2 つのタイムスタンプの差分（10,000 秒）

```sh
x epoch minus 1710000000 1700000000
```

例: 時間差を 1h30m 形式で出力

```sh
x epoch minus -H 1710000000
```

## 使用方法

```sh
x epoch minus
```