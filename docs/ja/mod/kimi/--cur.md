---
url: /ja/mod/kimi/--cur.md
---
# x kimi --cur

現在のセッションのデフォルト値の管理


::: info
- apikey: kimi code キーの API キーを設定する
- model: kimi code AI のモデルを設定する
- endpoint: エンドポイントを設定する（必須ではない）
- proxy: API リクエストのネットワークプロキシを設定する
:::


## 使用方法

```sh
x kimi --cur [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x kimi --cur clear](#x-kimi-cur-clear) | 現在のセッションで設定されたすべてのデフォルト値を消去し、設定レコードのデフォルト値に戻す |
| [x kimi --cur ls](#x-kimi-cur-ls) | セッション内のすべての現在の値を一覧表示する |


### x kimi --cur clear

現在のセッションで設定されたすべてのデフォルト値を消去し、設定レコードのデフォルト値に戻す


- **使用方法**:

```sh
x kimi --cur clear
```

### x kimi --cur ls

セッション内のすべての現在の値を一覧表示する


- **使用方法**:

```sh
x kimi --cur ls
```