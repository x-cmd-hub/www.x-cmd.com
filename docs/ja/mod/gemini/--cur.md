---
url: /ja/mod/gemini/--cur.md
---
# x gemini --cur

現在のセッションのデフォルト値の管理


::: info
- apikey: gemini キーの API キーを設定
- model: Gemini AI のモデルを設定
- endpoint: エンドポイントを設定（非必須）
- proxy: API リクエストのネットワークプロキシを設定
:::


## 使用方法

```sh
x gemini --cur [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy=` &#124; `endpoint=` |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gemini --cur clear](#x-gemini-cur-clear) | 現在のセッションで設定したすべてのデフォルト値を消去し、設定レコードのデフォルト値に戻す |


### x gemini --cur clear

現在のセッションで設定したすべてのデフォルト値を消去し、設定レコードのデフォルト値に戻す


- **使用方法**:

```sh
x gemini --cur clear
```