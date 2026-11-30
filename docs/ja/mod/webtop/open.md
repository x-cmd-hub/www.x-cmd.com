---
url: /ja/mod/webtop/open.md
---
# x webtop open

ブラウザで webtop コンテナのデスクトップを開くか、関連リソースのウェブサイトを訪問する

## 使用例

対話型 UI で利用可能な webtop コンテナを選択し、ブラウザで開く

```sh
x webtop open
```

ブラウザで x-webtop-40000 コンテナのデスクトップを開く

```sh
x webtop open x-webtop-40000
```

公式 Webtop GitHub を開く

```sh
x webtop open github
```

公式 Webtop ウェブサイトを開く

```sh
x webtop open default
```

## 使用方法

```sh
x webtop open|o [SUB_COMMAND] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | コンテナ |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x webtop open gh](#x-webtop-open-gh) | 公式 Webtop GitHub を開く |
| [x webtop open default](#x-webtop-open-default) | 公式 Webtop ウェブサイトを開く |


### x webtop open gh

公式 Webtop GitHub を開く


- **使用方法**:

```sh
x webtop open|o gh|github
```

### x webtop open default

公式 Webtop ウェブサイトを開く


- **使用方法**:

```sh
x webtop open|o default
```