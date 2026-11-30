---
url: /ja/mod/zhipu/--cfg.md
---
# x zhipu --cfg

apikey や model などの設定項目を管理

## 使用方法

```sh
x zhipu --cfg [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x zhipu --cfg clear](#x-zhipu-cfg-clear) | 現在のセッションで設定したすべての既定値を消去し、設定レコードの既定値に戻す |
| [x zhipu --cfg cat](#x-zhipu-cfg-cat) | セッション内のすべての現在の値を一覧表示 |


### x zhipu --cfg clear

現在のセッションで設定したすべての既定値を消去し、設定レコードの既定値に戻す


- **使用方法**:

```sh
x zhipu --cfg clear
```

### x zhipu --cfg cat

セッション内のすべての現在の値を一覧表示


- **使用方法**:

```sh
x zhipu --cfg cat
```