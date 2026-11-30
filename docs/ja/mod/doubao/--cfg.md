---
url: /ja/mod/doubao/--cfg.md
---
# x doubao --cfg

apikey や model などの設定項目を管理します

## 使用例

既定のモデルを doubao-seed-evolving に設定します。

```sh
x doubao --cfg model="doubao-seed-evolving"
```

doubao モジュールの現在の設定を表示します。

```sh
x doubao --cfg cat
```

## 使用方法

```sh
x doubao --cfg [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x doubao --cfg clear](#x-doubao-cfg-clear) | 現在のセッションで設定されたすべての既定値を消去し、設定レコードの既定値に戻します |
| [x doubao --cfg cat](#x-doubao-cfg-cat) | セッションの現在の値をすべて表示します |


### x doubao --cfg clear

現在のセッションで設定されたすべての既定値を消去し、設定レコードの既定値に戻します


- **使用方法**:

```sh
x doubao --cfg clear
```

### x doubao --cfg cat

セッションの現在の値をすべて表示します


- **使用方法**:

```sh
x doubao --cfg cat
```