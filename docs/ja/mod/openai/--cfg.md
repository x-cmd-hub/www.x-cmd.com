---
url: /ja/mod/openai/--cfg.md
---
# x openai --cfg

API キー、既定のプロキシなどの設定項目を管理する


::: info
- apikey: OpenAI の API キーを設定する
- model: OpenAI のモデルを設定する
- maxtoken: GPT の最大トークン数を設定する（任意）
- proxy: API リクエストのネットワークプロキシを設定する
:::


## 使用例

デフォルトモデルを gpt-5.1 に設定する。

```sh
x openai --cfg model="gpt-5.1"
```

openai モジュールの現在の設定を表示する。

```sh
x openai --cfg cat
```

## 使用方法

```sh
x openai --cfg [SUB_COMMAND] <#n>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy=` &#124; `maxtoken=` &#124; `endpoint=` |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x openai --cfg clear](#x-openai-cfg-clear) | 現在のセッションのすべての既定値を消去し、設定レコードの既定値に戻す |
| [x openai --cfg cat](#x-openai-cfg-cat) | セッション内の現在の値をすべて一覧表示する |


### x openai --cfg clear

現在のセッションのすべての既定値を消去し、設定レコードの既定値に戻す


- **使用方法**:

```sh
x openai --cfg clear
```

### x openai --cfg cat

セッション内の現在の値をすべて一覧表示する


- **使用方法**:

```sh
x openai --cfg cat
```