---
url: /ja/mod/grok/--cfg.md
---
# x grok --cfg

apikey やモデルなどの設定項目を管理

## 使用方法

```sh
x grok --cfg [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x grok --cfg clear](#x-grok-cfg-clear) | 現在のセッションで設定されたすべてのデフォルト値を消去し、設定レコードのデフォルト値に戻す |
| [x grok --cfg cat](#x-grok-cfg-cat) | セッションの現在の値をすべて一覧表示 |


### x grok --cfg clear

現在のセッションで設定されたすべてのデフォルト値を消去し、設定レコードのデフォルト値に戻す


- **使用方法**:

```sh
x grok --cfg clear
```

### x grok --cfg cat

セッションの現在の値をすべて一覧表示


- **使用方法**:

```sh
x grok --cfg cat
```