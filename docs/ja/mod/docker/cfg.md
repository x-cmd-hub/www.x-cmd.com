---
url: /ja/mod/docker/cfg.md
---
# x docker cfg

Docker モジュール関連の設定ファイルと設定を管理

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x docker cfg clear](#x-docker-cfg-clear) | セッションのすべての既定値を消去し、設定ファイルの既定値に戻す |
| [x docker cfg cat](#x-docker-cfg-cat) | 現在のセッションのすべての既定値を表示 |
| [x docker cfg set](#x-docker-cfg-set) | モジュールが使用する現在の Docker セッションの既定値を設定 |


### x docker cfg clear

セッションのすべての既定値を消去し、設定ファイルの既定値に戻す


- **使用方法**:

```sh
x docker cfg|--cfg clear
```

### x docker cfg cat

現在のセッションのすべての既定値を表示


- **使用方法**:

```sh
x docker cfg|--cfg cat
```

### x docker cfg set

モジュールが使用する現在の Docker セッションの既定値を設定


- **使用方法**:

```sh
x docker cfg|--cfg set [SUB_COMMAND] <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | `refitcnmirror=` &#124; `snapdefault=` |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x docker cfg set refitcnmirror=](#x-docker-cfg-set-refitcnmirror) | イメージ再構築時に中国ミラーを使用する（有効/無効） |
| [x docker cfg set snapdefault=](#x-docker-cfg-set-snapdefault) | snap ベースの実行で使用する既定のイメージ |


### x docker cfg set refitcnmirror=

イメージ再構築時に中国ミラーを使用する（有効/無効）


- **使用方法**:

```sh
x docker cfg|--cfg set refitcnmirror=
```

### x docker cfg set snapdefault=

snap ベースの実行で使用する既定のイメージ


- **使用方法**:

```sh
x docker cfg|--cfg set snapdefault=
```