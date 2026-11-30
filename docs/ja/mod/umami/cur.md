---
url: /ja/mod/umami/cur.md
---
# x umami cur

現在のセッションを管理するための Umami モジュール設定

## 使用方法

```sh
x umami cur|--cur [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x umami cur clear](#x-umami-cur-clear) | 現在のセッションで設定されたすべての既定値を消去し、設定レコードの既定値に戻す |
| [x umami cur ls](#x-umami-cur-ls) | セッション内のすべての現在値を一覧表示する |


### x umami cur clear

現在のセッションで設定されたすべての既定値を消去し、設定レコードの既定値に戻す


- **使用例**:

現在のセッションのすべての設定を消去する

```sh
x umami cur clear
```

- **使用方法**:

```sh
x umami cur|--cur clear
```

### x umami cur ls

セッション内のすべての現在値を一覧表示する


- **使用例**:

現在のセッション設定を表示する

```sh
x umami cur ls
```

- **使用方法**:

```sh
x umami cur|--cur ls
```