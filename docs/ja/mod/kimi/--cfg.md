---
url: /ja/mod/kimi/--cfg.md
---
# x kimi --cfg

設定管理。apikey やリクエストの既定のプロキシなどの設定を管理できます

## 使用例

kimi モジュールの現在の設定を表示する

```sh
x kimi --cfg cat
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x kimi --cfg cat](#x-kimi-cfg-cat) | 設定項目を出力する |
| [x kimi --cfg apikey=](#x-kimi-cfg-apikey) | apikey |
| [x kimi --cfg model=](#x-kimi-cfg-model) | モデル選択（デフォルト kimi-for-code） |
| [x kimi --cfg maxtoken=](#x-kimi-cfg-maxtoken) | 最大トークン数を設定する（必須ではない） |
| [x kimi --cfg set](#x-kimi-cfg-set) | kimi code の設定を行う |


### x kimi --cfg cat

設定項目を出力する


- **使用方法**:

```sh
x kimi --cfg|cfg cat
```

### x kimi --cfg apikey=

apikey


- **使用方法**:

```sh
x kimi --cfg|cfg apikey=
```

### x kimi --cfg model=

モデル選択（デフォルト kimi-for-code）


- **使用方法**:

```sh
x kimi --cfg|cfg model=
```

### x kimi --cfg maxtoken=

最大トークン数を設定する（必須ではない）


- **使用方法**:

```sh
x kimi --cfg|cfg maxtoken=
```

### x kimi --cfg set

kimi code の設定を行う


- **使用方法**:

```sh
x kimi --cfg|cfg set [SUB_COMMAND] <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x kimi --cfg set apikey=](#x-kimi-cfg-set-apikey) | apikey |
| [x kimi --cfg set model=](#x-kimi-cfg-set-model) | モデル選択（デフォルト kimi-for-code） |
| [x kimi --cfg set maxtoken=](#x-kimi-cfg-set-maxtoken) | 最大トークン数を設定する（必須ではない） |


### x kimi --cfg set apikey=

apikey


- **使用方法**:

```sh
x kimi --cfg|cfg set apikey=
```

### x kimi --cfg set model=

モデル選択（デフォルト kimi-for-code）


- **使用方法**:

```sh
x kimi --cfg|cfg set model=
```

### x kimi --cfg set maxtoken=

最大トークン数を設定する（必須ではない）


- **使用方法**:

```sh
x kimi --cfg|cfg set maxtoken=
```