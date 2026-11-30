---
url: /ja/mod/webtop/restart.md
---
# x webtop restart

Webtop コンテナを再起動する。

## 使用例

x-webtop-40000 という名前のコンテナを再起動する

```sh
x webtop container restart x-webtop-40000
```

サフィックス名が 40000 のコンテナを再起動する

```sh
x webtop container restart 40000
```

ID が 1c574bbf68f1 のコンテナを再起動する

```sh
x webtop container restart --id 1c574bbf68f1
```

## 使用方法

```sh
x webtop restart <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | コンテナ |
