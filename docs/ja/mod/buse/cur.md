---
url: /ja/mod/buse/cur.md
---
# x buse cur

現在の buse セッションの既定値を管理する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x buse cur set](#x-buse-cur-set) | モジュールが使用する現在の buse セッションの既定値を設定する |


### x buse cur set

モジュールが使用する現在の buse セッションの既定値を設定する


- **使用方法**:

```sh
x buse cur|--cur set [SUB_COMMAND] <#n>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#n` | `model=` &#124; `headless=` &#124; `mcp=` |


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x buse cur set model=](#x-buse-cur-set-model) | 使用するモデル |
| [x buse cur set headless=](#x-buse-cur-set-headless) | ブラウザのヘッドレスモードを有効または無効にする |
| [x buse cur set mcp=](#x-buse-cur-set-mcp) | MCP サーバーモードを有効または無効にする |


### x buse cur set model=

使用するモデル


- **使用方法**:

```sh
x buse cur|--cur set model=
```

### x buse cur set headless=

ブラウザのヘッドレスモードを有効または無効にする


- **使用方法**:

```sh
x buse cur|--cur set headless=
```

### x buse cur set mcp=

MCP サーバーモードを有効または無効にする


- **使用方法**:

```sh
x buse cur|--cur set mcp=
```