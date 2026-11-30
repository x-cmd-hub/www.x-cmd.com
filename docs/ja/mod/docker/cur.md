---
url: /ja/mod/docker/cur.md
---
# x docker cur

現在の Docker セッションの既定値を管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x docker cur set](#x-docker-cur-set) | モジュールが使用する現在の Docker セッションの既定値を設定 |


### x docker cur set

モジュールが使用する現在の Docker セッションの既定値を設定


- **使用方法**:

```sh
x docker cur|--cur set [SUB_COMMAND] <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | `refitcnmirror=` &#124; `snapdefault=` |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x docker cur set refitcnmirror=](#x-docker-cur-set-refitcnmirror) | イメージ再構築時に中国ミラーを使用する（有効/無効） |
| [x docker cur set snapdefault=](#x-docker-cur-set-snapdefault) | snap ベースの実行で使用する既定のイメージ |


### x docker cur set refitcnmirror=

イメージ再構築時に中国ミラーを使用する（有効/無効）


- **使用方法**:

```sh
x docker cur|--cur set refitcnmirror=
```

### x docker cur set snapdefault=

snap ベースの実行で使用する既定のイメージ


- **使用方法**:

```sh
x docker cur|--cur set snapdefault=
```