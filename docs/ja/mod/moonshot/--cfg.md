---
url: /ja/mod/moonshot/--cfg.md
---
# x moonshot --cfg

apikey などの設定項目を管理する

## 使用例

デフォルトのモデルを kimi-k2-0711-preview に設定する。

```sh
x moonshot --cfg model="kimi-k2-0711-preview "
```

moonshot モジュールの現在の設定を出力する。

```sh
x moonshot --cfg cat
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x moonshot --cfg cat](#x-moonshot-cfg-cat) | 設定項目を出力する |
| [x moonshot --cfg apikey=](#x-moonshot-cfg-apikey) | apikey |
| [x moonshot --cfg model=](#x-moonshot-cfg-model) | モデル選択（デフォルト kimi-latest） |
| [x moonshot --cfg maxtoken=](#x-moonshot-cfg-maxtoken) | 最大トークン数を設定する（必須ではない） |
| [x moonshot --cfg set](#x-moonshot-cfg-set) | moonshot の設定を行う |
| [x moonshot --cfg rm](#x-moonshot-cfg-rm) | 指定した設定項目を削除する |


### x moonshot --cfg cat

設定項目を出力する


- **使用方法**:

```sh
x moonshot --cfg|cfg cat
```

### x moonshot --cfg apikey=

apikey


- **使用方法**:

```sh
x moonshot --cfg|cfg apikey=
```

### x moonshot --cfg model=

モデル選択（デフォルト kimi-latest）


- **使用方法**:

```sh
x moonshot --cfg|cfg model=
```

### x moonshot --cfg maxtoken=

最大トークン数を設定する（必須ではない）


- **使用方法**:

```sh
x moonshot --cfg|cfg maxtoken=
```

### x moonshot --cfg set

moonshot の設定を行う


- **使用方法**:

```sh
x moonshot --cfg|cfg set [SUB_COMMAND] <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x moonshot --cfg set apikey=](#x-moonshot-cfg-set-apikey) | apikey |
| [x moonshot --cfg set model=](#x-moonshot-cfg-set-model) | モデル選択（デフォルト kimi-latest） |
| [x moonshot --cfg set maxtoken=](#x-moonshot-cfg-set-maxtoken) | 最大トークン数を設定する（必須ではない） |


### x moonshot --cfg set apikey=

apikey


- **使用方法**:

```sh
x moonshot --cfg|cfg set apikey=
```

### x moonshot --cfg set model=

モデル選択（デフォルト kimi-latest）


- **使用方法**:

```sh
x moonshot --cfg|cfg set model=
```

### x moonshot --cfg set maxtoken=

最大トークン数を設定する（必須ではない）


- **使用方法**:

```sh
x moonshot --cfg|cfg set maxtoken=
```

### x moonshot --cfg rm

指定した設定項目を削除する


- **使用方法**:

```sh
x moonshot --cfg|cfg rm
```