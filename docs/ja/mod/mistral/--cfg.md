---
url: /ja/mod/mistral/--cfg.md
---
# x mistral --cfg

apikey などの設定項目を管理します

## 使用例

デフォルトモデルを mistral-small に設定する。

```sh
x mistral --cfg model="mistral-small"
```

mistral モジュールの現在の設定を出力する。

```sh
x mistral --cfg cat
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x mistral --cfg cat](#x-mistral-cfg-cat) | 設定項目を出力する |
| [x mistral --cfg apikey=](#x-mistral-cfg-apikey) | apikey |
| [x mistral --cfg model=](#x-mistral-cfg-model) | モデルの選択（デフォルト mistral-pro） |
| [x mistral --cfg maxtoken=](#x-mistral-cfg-maxtoken) | 最大トークン数を設定する（必須ではない） |
| [x mistral --cfg set](#x-mistral-cfg-set) | mistral の設定を行う |
| [x mistral --cfg rm](#x-mistral-cfg-rm) | 指定した設定項目を削除する |


### x mistral --cfg cat

設定項目を出力する


- **使用方法**:

```sh
x mistral --cfg cat
```

### x mistral --cfg apikey=

apikey


- **使用方法**:

```sh
x mistral --cfg apikey=
```

### x mistral --cfg model=

モデルの選択（デフォルト mistral-pro）


- **使用方法**:

```sh
x mistral --cfg model=
```

### x mistral --cfg maxtoken=

最大トークン数を設定する（必須ではない）


- **使用方法**:

```sh
x mistral --cfg maxtoken=
```

### x mistral --cfg set

mistral の設定を行う


- **使用方法**:

```sh
x mistral --cfg set [SUB_COMMAND] <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x mistral --cfg set apikey=](#x-mistral-cfg-set-apikey) | apikey |
| [x mistral --cfg set model=](#x-mistral-cfg-set-model) | モデルの選択（デフォルト mistral-pro） |
| [x mistral --cfg set maxtoken=](#x-mistral-cfg-set-maxtoken) | 最大トークン数を設定する（必須ではない） |


### x mistral --cfg set apikey=

apikey


- **使用方法**:

```sh
x mistral --cfg set apikey=
```

### x mistral --cfg set model=

モデルの選択（デフォルト mistral-pro）


- **使用方法**:

```sh
x mistral --cfg set model=
```

### x mistral --cfg set maxtoken=

最大トークン数を設定する（必須ではない）


- **使用方法**:

```sh
x mistral --cfg set maxtoken=
```

### x mistral --cfg rm

指定した設定項目を削除する


- **使用方法**:

```sh
x mistral --cfg rm
```