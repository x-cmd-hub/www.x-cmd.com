---
url: /ja/mod/grok/--cur.md
---
# x grok --cur

現在のセッションのデフォルト値の管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x grok --cur set](#x-grok-cur-set) | grok の設定を行う |


### x grok --cur set

grok の設定を行う


- **使用方法**:

```sh
x grok --cur set [SUB_COMMAND] <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x grok --cur set apikey=](#x-grok-cur-set-apikey) | apikey |
| [x grok --cur set model=](#x-grok-cur-set-model) | モデル選択 |
| [x grok --cur set maxtoken=](#x-grok-cur-set-maxtoken) | 最大トークン数を設定する（必須ではない） |


### x grok --cur set apikey=

apikey


- **使用方法**:

```sh
x grok --cur set apikey=
```

### x grok --cur set model=

モデル選択


- **使用方法**:

```sh
x grok --cur set model=
```

### x grok --cur set maxtoken=

最大トークン数を設定する（必須ではない）


- **使用方法**:

```sh
x grok --cur set maxtoken=
```