---
url: /ja/mod/mistral/--cur.md
---
# x mistral --cur

現在のセッションのデフォルト値の管理


::: info
- apikey: mistral の API キーを設定する
- model: mistral ai のモデルを設定する
- endpoint: エンドポイントを設定する（必須ではない）
- proxy: API リクエストのネットワークプロキシを設定する
:::


## 使用方法

```sh
x mistral --cur [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mistral --cur clear](#x-mistral-cur-clear) | 現在のセッションで設定されたすべてのデフォルト値を消去し、設定レコードのデフォルト値に戻す |
| [x mistral --cur ls](#x-mistral-cur-ls) | セッションの現在の値をすべて一覧表示する |


### x mistral --cur clear

現在のセッションで設定されたすべてのデフォルト値を消去し、設定レコードのデフォルト値に戻す


- **使用方法**:

```sh
x mistral --cur clear
```

### x mistral --cur ls

セッションの現在の値をすべて一覧表示する


- **使用方法**:

```sh
x mistral --cur ls
```