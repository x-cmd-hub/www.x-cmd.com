---
url: /ja/mod/humantime/auto.md
---
# x humantime auto

入力タイプを自動判別して変換する（デフォルトのサブコマンド）

## 使用例

例: 整数は自動的に 1h へ変換される

```sh
x humantime 3600
```

例: 文字列は自動的に 9000秒 へ変換される

```sh
x humantime 2h30m
```

## 使用方法

```sh
x humantime auto <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | 時間値（整数 → 可読形式、文字列 → 秒数） |
