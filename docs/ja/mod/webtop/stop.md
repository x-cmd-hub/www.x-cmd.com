---
url: /ja/mod/webtop/stop.md
---
# x webtop stop

webtop コンテナを停止する

## 使用例

x-webtop-40000 という名前のコンテナを停止する

```sh
x webtop container stop x-webtop-40000
```

サフィックス名が 40000 のコンテナを停止する

```sh
x webtop container stop 40000
```

ID が 1c574bbf68f1 のコンテナを停止する

```sh
x webtop container stop --id 1c574bbf68f1
```

すべての webtop コンテナを停止する

```sh
x webtop container stop --all
```

## 使用方法

```sh
x webtop stop [SUB_COMMAND] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | コンテナ |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x webtop stop --all](#x-webtop-stop-all) | すべての webtop コンテナを停止する |


### x webtop stop --all

すべての webtop コンテナを停止する


- **使用方法**:

```sh
x webtop stop --all|-a
```