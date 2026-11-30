---
url: /ja/mod/epoch/day.md
---
# x epoch day

現在の整数日番号（epoch/86400、同一日内は一定）

## 使用例

例: 現在の整数日番号

```sh
x epoch day
```

例: 日番号をパスのセグメントに使う（日別アーカイブに向いている）

```sh
mkdir -p "$HOME/data/$(x epoch day)"
```

## 使用方法

```sh
x epoch day|day_
```