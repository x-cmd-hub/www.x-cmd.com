---
url: /ja/mod/coincap/--cur.md
---
# x coincap --cur

現在のセッションのデフォルト値の管理


::: info
- apikey: CoinCap の API キーを設定する
- proxy: API リクエスト用のネットワークプロキシを設定する
:::


## 使用方法

```sh
x coincap --cur [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `proxy=` |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x coincap --cur clear](#x-coincap-cur-clear) | 現在のセッションで設定したすべてのデフォルト値を消去し、設定レコードのデフォルト値に戻す |


### x coincap --cur clear

現在のセッションで設定したすべてのデフォルト値を消去し、設定レコードのデフォルト値に戻す


- **使用方法**:

```sh
x coincap --cur clear
```