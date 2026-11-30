---
url: /ja/mod/bakman/clean.md
---
# x bakman clean

古いバックアップを削除し、最新 N 件を保持

## 使用例

例: 最新 5 件のバックアップを保持（デフォルト）

```sh
x bakman clean /path/to/config.json
```

例: 最新 10 件のバックアップを保持（任意の数）

```sh
x bakman clean /path/to/config.json 10
```

## 使用方法

```sh
x bakman clean <#1> <#2>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | バックアップを整理するファイルパス |
| `#2` | 保持するバックアップの数（デフォルト: 5） |
