---
url: /ja/mod/humantime/tosec.md
---
# x humantime tosec

可読形式を秒数に変換（既定では整数、--decimal で小数点付き）


::: info
`mo`（月）と `y`（年）は受け付けません — 曖昧さを避け解析を一意にするため、`tosec_` は純粋な時間単位のみを扱います。
:::


## 使用例

例: 2h30m を 9000秒（整数）に

```sh
x humantime tosec 2h30m
```

例: 小数点付きで 9000.000 を出力

```sh
x humantime tosec --decimal 2h30m
```

例: 1日を 86400秒に

```sh
x humantime tosec 1d
```

## 使用方法

```sh
x humantime tosec <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | 時間文字列（例: 1d, 2h30m, 90s） |
