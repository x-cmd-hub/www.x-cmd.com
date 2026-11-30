---
url: /ja/mod/openai/--cur.md
---
# x openai --cur

現在のセッションの既定値を管理する


::: info
- apikey: GPT の API キーを設定する
- model: GPT のモデルを設定する
- maxtoken: GPT の最大トークン数を設定する
- proxy: API リクエストのネットワークプロキシを設定する
:::


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x openai --cur set](#x-openai-cur-set) | OpenAI の設定を行う |


### x openai --cur set

OpenAI の設定を行う


- **使用方法**:

```sh
x openai --cur set [SUB_COMMAND] <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy=` &#124; `maxtoken=` &#124; `endpoint=` |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x openai --cur set apikey=](#x-openai-cur-set-apikey) | API キー |
| [x openai --cur set model=](#x-openai-cur-set-model) | モデルの選択 |
| [x openai --cur set proxy=](#x-openai-cur-set-proxy) | プロキシを設定 |
| [x openai --cur set maxtoken=](#x-openai-cur-set-maxtoken) | 最大トークン数を設定（任意） |
| [x openai --cur set endpoint=](#x-openai-cur-set-endpoint) | エンドポイントを設定 |


### x openai --cur set apikey=

API キー


- **使用方法**:

```sh
x openai --cur set apikey=
```

### x openai --cur set model=

モデルの選択


- **使用方法**:

```sh
x openai --cur set model=
```

### x openai --cur set proxy=

プロキシを設定


- **使用方法**:

```sh
x openai --cur set proxy=
```

### x openai --cur set maxtoken=

最大トークン数を設定（任意）


- **使用方法**:

```sh
x openai --cur set maxtoken=
```

### x openai --cur set endpoint=

エンドポイントを設定


- **使用方法**:

```sh
x openai --cur set endpoint=
```