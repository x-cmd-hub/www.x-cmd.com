---
url: /ja/mod/clawhub/--cfg.md
---
# x clawhub --cfg

設定項目の管理（閲覧/設定/削除）

## 使用例

clawhub モジュールの現在の設定を出力する

```sh
x clawhub --cfg cat
```

メインサイトに戻す（ミラー同期が遅れているときに便利）

```sh
x clawhub --cfg endpoint="https://clawhub.ai"
```

## 使用方法

```sh
x clawhub --cfg [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x clawhub --cfg clear](#x-clawhub-cfg-clear) | 現在のセッションで設定されたすべての既定値を消去し、設定レコードの既定値に戻す |
| [x clawhub --cfg cat](#x-clawhub-cfg-cat) | セッション内の現在の値をすべて一覧表示する |


### x clawhub --cfg clear

現在のセッションで設定されたすべての既定値を消去し、設定レコードの既定値に戻す


- **使用方法**:

```sh
x clawhub --cfg clear
```

### x clawhub --cfg cat

セッション内の現在の値をすべて一覧表示する


- **使用方法**:

```sh
x clawhub --cfg cat
```