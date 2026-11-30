---
url: /ja/mod/webtop/start.md
---
# x webtop start

停止中の Webtop コンテナを起動する。

## 使用例

x-webtop-40000 という名前のコンテナを起動する

```sh
x webtop container start x-webtop-40000
```

サフィックス名が 40000 のコンテナを起動する

```sh
x webtop container start 40000
```

ID が 1c574bbf68f1 のコンテナを起動する

```sh
x webtop container start --id 1c574bbf68f1
```

## 使用方法

```sh
x webtop start <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | コンテナ |
