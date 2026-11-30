---
url: /ja/mod/moonshot/--cur.md
---
# x moonshot --cur

現在のセッションのデフォルト値の管理


::: info
- apikey: moonshot の API キーを設定する
- model: moonshot AI のモデルを設定する
- endpoint: エンドポイントを設定する（必須ではない）
- proxy: API リクエストのネットワークプロキシを設定する
:::


## 使用方法

```sh
x moonshot --cur [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x moonshot --cur clear](#x-moonshot-cur-clear) | 現在のセッションで設定されたすべてのデフォルト値を消去し、設定レコードのデフォルト値に戻す |
| [x moonshot --cur ls](#x-moonshot-cur-ls) | セッション内のすべての現在の値を一覧表示する |


### x moonshot --cur clear

現在のセッションで設定されたすべてのデフォルト値を消去し、設定レコードのデフォルト値に戻す


- **使用方法**:

```sh
x moonshot --cur clear
```

### x moonshot --cur ls

セッション内のすべての現在の値を一覧表示する


- **使用方法**:

```sh
x moonshot --cur ls
```