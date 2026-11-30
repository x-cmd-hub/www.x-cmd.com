---
url: /ja/mod/gcal/cfg.md
---
# x gcal cfg

設定ファイルと環境設定（国コードやカレンダー形式など）を管理する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gcal cfg clear](#x-gcal-cfg-clear) | 現在のセッションで設定したすべての既定値を消去し、設定レコードの既定値に戻す |
| [x gcal cfg cat](#x-gcal-cfg-cat) | セッションの現在の値をすべて一覧表示する |
| [x gcal cfg set](#x-gcal-cfg-set) | 国コードやカレンダー形式を含め、現在セッションの既定値を設定する |


### x gcal cfg clear

現在のセッションで設定したすべての既定値を消去し、設定レコードの既定値に戻す


- **使用方法**:

```sh
x gcal cfg|--cfg clear
```

### x gcal cfg cat

セッションの現在の値をすべて一覧表示する


- **使用方法**:

```sh
x gcal cfg|--cfg cat
```

### x gcal cfg set

国コードやカレンダー形式を含め、現在セッションの既定値を設定する


- **使用方法**:

```sh
x gcal cfg|--cfg set [SUB_COMMAND] <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | `cc=` &#124; `type=` |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gcal cfg set cc=](#x-gcal-cfg-set-cc) | 祝日カレンダーの既定の国コード |
| [x gcal cfg set type=](#x-gcal-cfg-set-type) | カレンダー形式の種類 |


### x gcal cfg set cc=

祝日カレンダーの既定の国コード


- **使用方法**:

```sh
x gcal cfg|--cfg set cc=
```

### x gcal cfg set type=

カレンダー形式の種類


- **使用方法**:

```sh
x gcal cfg|--cfg set type=
```