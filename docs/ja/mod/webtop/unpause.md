---
url: /ja/mod/webtop/unpause.md
---
# x webtop unpause

webtop コンテナ内のプロセスを再開する

## 使用例

x-webtop-40000 コンテナ内のすべてのプロセスを再開する

```sh
x webtop container unpause x-webtop-40000
```

ID が 1c574bbf68f1 のコンテナ内のプロセスを再開する

```sh
x webtop container unpause --id 1c574bbf68f1
```

webtop コンテナ内のすべてのプロセスを再開する

```sh
x webtop container unpause --all
```

## 使用方法

```sh
x webtop unpause [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | コンテナ |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x webtop unpause --all](#x-webtop-unpause-all) | すべての webtop コンテナ |


### x webtop unpause --all

すべての webtop コンテナ


- **使用方法**:

```sh
x webtop unpause --all|-a
```