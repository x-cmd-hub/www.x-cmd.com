---
url: /ja/mod/lms/--cfg.md
---
# x lms --cfg

設定の管理

## 使用方法

```sh
x lms --cfg [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `model=` &#124; `endpoint=` &#124; `maxtoken=` &#124; `temperature=` |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x lms --cfg clear](#x-lms-cfg-clear) | 現在のセッションで設定されたすべての既定値を消去し、設定レコードの既定値に戻す |
| [x lms --cfg cat](#x-lms-cfg-cat) | セッション内の現在の値をすべて一覧表示する |


### x lms --cfg clear

現在のセッションで設定されたすべての既定値を消去し、設定レコードの既定値に戻す


- **使用方法**:

```sh
x lms --cfg clear
```

### x lms --cfg cat

セッション内の現在の値をすべて一覧表示する


- **使用方法**:

```sh
x lms --cfg cat
```