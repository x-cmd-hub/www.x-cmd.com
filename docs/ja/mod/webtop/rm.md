---
url: /ja/mod/webtop/rm.md
---
# x webtop rm

webtop コンテナを削除する

## 使用例

x-webtop-40000 という名前のコンテナを削除する

```sh
x webtop container rm x-webtop-40000
```

サフィックス名が 40000 のコンテナを削除する

```sh
x webtop container rm 40000
```

ID が 1c574bbf68f1 のコンテナを削除する

```sh
x webtop container rm --id 1c574bbf68f1
```

## 使用方法

```sh
x webtop rm <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | コンテナ |
