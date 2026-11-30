---
url: /ja/mod/webtop/--cur.md
---
# x webtop --cur

現在のセッションを管理する webtop 設定

## 使用例

現在のセッションで webtop コンテナを有効にする際に、デフォルトで Ubuntu システム環境を使用する

```sh
x webtop --cur os=ubuntu
```

セッション内のすべての現在の値を一覧表示する

```sh
x webtop --cur ls
```

## 使用方法

```sh
x webtop --cur|cur [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `os=` &#124; `desktop=` &#124; `timezone=` &#124; `locale=` &#124; `user=` ... |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x webtop --cur clear](#x-webtop-cur-clear) | 現在のセッションで設定されたすべての既定値を消去し、設定レコードの既定値を復元する |
| [x webtop --cur ls](#x-webtop-cur-ls) | セッション内のすべての現在の値を一覧表示する |


### x webtop --cur clear

現在のセッションで設定されたすべての既定値を消去し、設定レコードの既定値を復元する


- **使用方法**:

```sh
x webtop --cur|cur clear
```

### x webtop --cur ls

セッション内のすべての現在の値を一覧表示する


- **使用方法**:

```sh
x webtop --cur|cur ls
```