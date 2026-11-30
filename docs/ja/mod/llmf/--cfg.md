---
url: /ja/mod/llmf/--cfg.md
---
# x llmf --cfg

永続的な設定のための構成管理

## 使用方法

```sh
x llmf --cfg [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `model=` &#124; `endpoint=` |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x llmf --cfg clear](#x-llmf-cfg-clear) | セッションのカスタム設定を消去し、既定値に戻す |
| [x llmf --cfg cat](#x-llmf-cfg-cat) | 現在のすべての設定値を表示する |


### x llmf --cfg clear

セッションのカスタム設定を消去し、既定値に戻す


- **使用方法**:

```sh
x llmf --cfg clear
```

### x llmf --cfg cat

現在のすべての設定値を表示する


- **使用方法**:

```sh
x llmf --cfg cat
```