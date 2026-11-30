---
url: /ja/mod/webtop/pause.md
---
# x webtop pause

webtop コンテナ内のすべてのプロセスを一時停止する

## 使用例

x-webtop-40000 コンテナ内のすべてのプロセスを一時停止する

```sh
x webtop container pause x-webtop-40000
```

ID が 1c574bbf68f1 のコンテナ内のプロセスを一時停止する

```sh
x webtop container pause --id 1c574bbf68f1
```

webtop コンテナ内のすべてのプロセスを一時停止する

```sh
x webtop container pause --all
```

## 使用方法

```sh
x webtop pause [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | コンテナ |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x webtop pause --all](#x-webtop-pause-all) | すべての webtop コンテナ |


### x webtop pause --all

すべての webtop コンテナ


- **使用方法**:

```sh
x webtop pause --all|-a
```