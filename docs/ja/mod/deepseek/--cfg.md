---
url: /ja/mod/deepseek/--cfg.md
---
# x deepseek --cfg

apikey や model などの設定項目を管理する

## 使用例

デフォルトのモデルを deepseek-reasoner に設定する。

```sh
x deepseek --cfg model="deepseek-reasoner"
```

deepseek モジュールの現在の設定を表示する。

```sh
x deepseek --cfg cat
```

## 使用方法

```sh
x deepseek --cfg [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x deepseek --cfg clear](#x-deepseek-cfg-clear) | 現在のセッションで設定したすべての既定値を消去し、設定レコードの既定値に戻す |
| [x deepseek --cfg cat](#x-deepseek-cfg-cat) | セッション内の現在の値をすべて一覧表示する |


### x deepseek --cfg clear

現在のセッションで設定したすべての既定値を消去し、設定レコードの既定値に戻す


- **使用方法**:

```sh
x deepseek --cfg clear
```

### x deepseek --cfg cat

セッション内の現在の値をすべて一覧表示する


- **使用方法**:

```sh
x deepseek --cfg cat
```