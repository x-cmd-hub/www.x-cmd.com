---
url: /ja/mod/lua.md
---
# x lua

Lua の開発体験を向上させるモジュール。Lua プロジェクト開発に必要な一般的な機能を追加します

## 使用例

Lua コードを実行する

```sh
x lua ./hi.lua
```

Lua プロジェクトを初期化する

```sh
x lua init
```

lua-cjson モジュールをインストールする（luarocks を使用）

```sh
x lua i lua-cjson
```

Lua コードをチェックする

```sh
x lua check ./hi.lua
```
## はじめに



`x lua` は Lua の開発体験を向上させることを目指したモジュールです。Windows、Linux、macOS などのプラットフォームに対応し、Lua プロジェクトで必要になる機能（Lua プロジェクトの初期化、Lua 拡張のダウンロードとインストール、Lua コードの構文チェック、Lua コードのフォーマット）を提供します。



## x lua が使う Lua のバージョン



`x lua` は、ユーザーが現在使っている Lua のバージョンを既定で使います。ユーザーの環境に Lua がない場合、`x lua` モジュールは [x-cmd のパッケージシステムが提供する Lua](https://x-cmd.com/pkg/lua)、つまり x-cmd チームがコンパイルしたバージョン 5.4.6 をインストールして呼び出します。x-cmd チームが Lua をコンパイルする手順は、主に [LuaBinaries](https://luabinaries.sourceforge.net/) と [Homebrew](https://brew.sh/) のやり方に倣い、Lua コミュニティとの整合性を保つようにしています。



## x-cmd による LUA_PATH と LUA_CPATH の考慮


1. `LUA_PATH` には 6 層のディレクトリを設定し、検索の優先度が高い順に次のようになります:
   - `./`: Lua を実行する現在のディレクトリ。
   - `./lua_modules/`: 現在の Lua プロジェクトの Lua モジュールを置くディレクトリ。
   - `$LUA_PATH_WS/`: Lua のワークスペースディレクトリ。既定値は空で、ユーザーが指定しない限り空のままです。
   - `$HOME/.luarocks/share/lua/`: luarocks のグローバルな Lua モジュールを置くディレクトリ。
   - `${___X_CMD_ROOT_MOD}/lua/lib/share/`: x-cmd の Lua モジュールの Lua モジュールを置くディレクトリ。
   - `;;`: 元の LUA_PATH の既定のパス。


2. `LUA_CPATH` には 5 層のディレクトリを設定し、検索の優先度が高い順に次のようになります:
   - `./`: Lua を実行する現在のディレクトリ。
   - `./lua_modules/`: 現在の Lua プロジェクトの Lua lib を置くディレクトリ。
   - `$LUA_PATH_WS/`: Lua のワークスペースディレクトリ。既定値は空で、ユーザーが指定しない限り空のままです。
   - `$HOME/.luarocks/lib/lua/$LUA_version/`: luarocks のグローバルな Lua lib を置くディレクトリ。
   - `usr/local/lib/lua/$LUA_version/`: システムの Lua lib を置くディレクトリ。


3. `.so`、`.dll`、`.dylib` については、`LUA_CPATH` に追加の調整を加えています:
   - Linux プラットフォームでは、Lua は `LUA_CPATH` が設定した 5 層のディレクトリから `.so` ファイルを見つけられます。
   - macOS プラットフォームでは、Lua は `LUA_CPATH` が設定した 5 層のディレクトリから `.so` と `.dylib` ファイルを見つけられます。
   - Windows プラットフォームでは、Lua は `LUA_CPATH` が設定した 5 層のディレクトリから `.dll` ファイルを見つけられます。



## x lua の開発状況



x-cmd チームによる `x lua` モジュールの開発は初期段階にあり、私たちはより良い解決策を探り続けています。いま実装済みの機能（Lua プロジェクトの初期化、Lua モジュールのダウンロードとインストール、Lua コードの構文チェックなど）は、主に `x luarocks` モジュールとサードパーティの Lua 拡張に依存しています。

## 使用方法

```sh
x lua [SUB_COMMAND] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | Lua スクリプト |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x lua --exec](#x-lua-exec) | Lua インタプリタを実行する |
| [x lua --luac](#x-lua-luac) | Lua コードをコンパイルする |
| [x lua init](#x-lua-init) | Lua プロジェクトを初期化する |
| [x lua install](#x-lua-install) | Lua モジュールをインストールする（luarocks を使用） |
| [x lua check](#x-lua-check) | Lua コードの構文と形式をチェックする |
| [x lua format](#x-lua-format) | Lua コードを整形する |
| [x lua static](#x-lua-static) | Lua コードを単一のバイナリにコンパイルする |


### x lua --exec

Lua インタプリタを実行する


- **使用方法**:

```sh
x lua --exec|run <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Lua スクリプト |


### x lua --luac

Lua コードをコンパイルする


- **使用方法**:

```sh
x lua --luac|c <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Lua スクリプト |


### x lua init

Lua プロジェクトを初期化する


- **使用方法**:

```sh
x lua init
```

### x lua install

Lua モジュールをインストールする（luarocks を使用）


- **使用方法**:

```sh
x lua install|i <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Lua モジュール |


### x lua check

Lua コードの構文と形式をチェックする


- **使用方法**:

```sh
x lua check <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Lua スクリプト |


### x lua format

Lua コードを整形する


- **使用方法**:

```sh
x lua format <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Lua スクリプト |


### x lua static

Lua コードを単一のバイナリにコンパイルする


- **使用方法**:

```sh
x lua static <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Lua スクリプト |
