---
url: /ja/mod/hn/cfg.md
---
# x hn cfg

データの保存期間、データ場所、プロキシなどの設定項目を管理します

## 使用方法

```sh
x hn cfg [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `story_timeout=` &#124; `index_timeout=` &#124; `datadir=` &#124; `proxy=` |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x hn cfg clear](#x-hn-cfg-clear) | 現在のセッションで設定されたすべての既定値を消去し、設定レコードの既定値に戻す |
| [x hn cfg cat](#x-hn-cfg-cat) | セッションの現在の値をすべて一覧表示する |


### x hn cfg clear

現在のセッションで設定されたすべての既定値を消去し、設定レコードの既定値に戻す


- **使用方法**:

```sh
x hn cfg clear
```

### x hn cfg cat

セッションの現在の値をすべて一覧表示する


- **使用方法**:

```sh
x hn cfg cat
```