---
url: /ja/mod/buse/cfg.md
---
# x buse cfg

buse モジュールの設定ファイルと環境設定を管理する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x buse cfg clear](#x-buse-cfg-clear) | セッションのすべての既定値を消去し、設定ファイルの既定値に戻す |
| [x buse cfg cat](#x-buse-cfg-cat) | 現在のセッションのすべての既定値を表示する |
| [x buse cfg set](#x-buse-cfg-set) | モジュールが使用する現在の buse セッションの既定値を設定する |


### x buse cfg clear

セッションのすべての既定値を消去し、設定ファイルの既定値に戻す


- **使用方法**:

```sh
x buse cfg|--cfg clear
```

### x buse cfg cat

現在のセッションのすべての既定値を表示する


- **使用方法**:

```sh
x buse cfg|--cfg cat
```

### x buse cfg set

モジュールが使用する現在の buse セッションの既定値を設定する


- **使用方法**:

```sh
x buse cfg|--cfg set [SUB_COMMAND] <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | `model=` &#124; `headless=` &#124; `mcp=` |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x buse cfg set model=](#x-buse-cfg-set-model) | 使用するモデル |
| [x buse cfg set headless=](#x-buse-cfg-set-headless) | ブラウザのヘッドレスモードを有効または無効にする |
| [x buse cfg set mcp=](#x-buse-cfg-set-mcp) | MCP サーバーモードを有効または無効にする |


### x buse cfg set model=

使用するモデル


- **使用方法**:

```sh
x buse cfg|--cfg set model=
```

### x buse cfg set headless=

ブラウザのヘッドレスモードを有効または無効にする


- **使用方法**:

```sh
x buse cfg|--cfg set headless=
```

### x buse cfg set mcp=

MCP サーバーモードを有効または無効にする


- **使用方法**:

```sh
x buse cfg|--cfg set mcp=
```