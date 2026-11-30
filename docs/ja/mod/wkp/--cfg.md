---
url: /ja/mod/wkp/--cfg.md
---
# x wkp --cfg

プロキシや API エンドポイントなど設定項目を管理する


::: info
- proxy: API リクエストのネットワークプロキシを設定する
- endpoint: API リクエストのエンドポイントを設定する（非必須）
:::


## 使用方法

```sh
x wkp --cfg [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `proxy=` &#124; `endpoint=` |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x wkp --cfg clear](#x-wkp-cfg-clear) | 現在のセッションで設定したすべてのデフォルト値を消去し、設定レコードのデフォルト値に戻す |
| [x wkp --cfg cat](#x-wkp-cfg-cat) | セッションのすべての現在の値を取得する |


### x wkp --cfg clear

現在のセッションで設定したすべてのデフォルト値を消去し、設定レコードのデフォルト値に戻す


- **使用方法**:

```sh
x wkp --cfg clear
```

### x wkp --cfg cat

セッションのすべての現在の値を取得する


- **使用方法**:

```sh
x wkp --cfg cat
```