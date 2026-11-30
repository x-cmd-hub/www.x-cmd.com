---
url: /ja/mod/humantime/fromsec.md
---
# x humantime fromsec

秒数を可読形式に変換（例: 3600 → 1h）

## 使用例

例: 3600秒を 1h に

```sh
x humantime fromsec 3600
```

例: 3661.5秒を 1h1m1.5s に

```sh
x humantime fromsec 3661.5
```

## 使用方法

```sh
x humantime fromsec <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | 秒数（小数可、例: 3661.5） |
