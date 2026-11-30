---
url: /ja/mod/gemini/--cfg.md
---
# x gemini --cfg

apikey などの設定項目を管理


::: info
- apikey: gemini キーの API キーを設定
- model: Gemini AI のモデルを設定
- temperature: Gemini AI のテキスト生成のランダム性を設定
- proxy: API リクエストのネットワークプロキシを設定
:::


## 使用例

デフォルトモデルを gemini-3-pro-preview に設定する

```sh
x gemini --cfg model="gemini-3-pro-preview"
```

gemini モジュールの現在の設定を出力する

```sh
x gemini --cfg cat
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gemini --cfg cat](#x-gemini-cfg-cat) | 設定項目を出力する |
| [x gemini --cfg apikey=](#x-gemini-cfg-apikey) | apikey |
| [x gemini --cfg model=](#x-gemini-cfg-model) | モデルを選択 |
| [x gemini --cfg proxy=](#x-gemini-cfg-proxy) | プロキシを設定 |
| [x gemini --cfg endpoint=](#x-gemini-cfg-endpoint) | API エンドポイント。[デフォルト: https://generativelanguage.googleapis.com] |
| [x gemini --cfg set](#x-gemini-cfg-set) | gemini の設定 |
| [x gemini --cfg rm](#x-gemini-cfg-rm) | 指定した設定項目を削除する |


### x gemini --cfg cat

設定項目を出力する


- **使用方法**:

```sh
x gemini --cfg cat
```

### x gemini --cfg apikey=

apikey


- **使用方法**:

```sh
x gemini --cfg apikey=
```

### x gemini --cfg model=

モデルを選択


- **使用方法**:

```sh
x gemini --cfg model=
```

### x gemini --cfg proxy=

プロキシを設定


- **使用方法**:

```sh
x gemini --cfg proxy=
```

### x gemini --cfg endpoint=

API エンドポイント。[デフォルト: https://generativelanguage.googleapis.com]


- **使用方法**:

```sh
x gemini --cfg endpoint=
```

### x gemini --cfg set

gemini の設定


- **使用方法**:

```sh
x gemini --cfg set [SUB_COMMAND] <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy` &#124; `endpoint=` |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x gemini --cfg set apikey=](#x-gemini-cfg-set-apikey) | 個人アクセストークン |
| [x gemini --cfg set model=](#x-gemini-cfg-set-model) | モデルを選択 |
| [x gemini --cfg set proxy=](#x-gemini-cfg-set-proxy) | プロキシ設定 |
| [x gemini --cfg set endpoint=](#x-gemini-cfg-set-endpoint) | API エンドポイント。[デフォルト: https://generativelanguage.googleapis.com] |


### x gemini --cfg set apikey=

個人アクセストークン


- **使用方法**:

```sh
x gemini --cfg set apikey=
```

### x gemini --cfg set model=

モデルを選択


- **使用方法**:

```sh
x gemini --cfg set model=
```

### x gemini --cfg set proxy=

プロキシ設定


- **使用方法**:

```sh
x gemini --cfg set proxy=
```

### x gemini --cfg set endpoint=

API エンドポイント。[デフォルト: https://generativelanguage.googleapis.com]


- **使用方法**:

```sh
x gemini --cfg set endpoint=
```

### x gemini --cfg rm

指定した設定項目を削除する


- **使用方法**:

```sh
x gemini --cfg rm
```