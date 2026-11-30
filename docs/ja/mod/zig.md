---
url: /ja/mod/zig.md
---
# x zig

zig コマンドの拡張機能


::: tip
`x zig help` を実行して Zig のネイティブコマンドのヘルプを取得します
:::


## 使用例

C コンパイルを初期化する

```sh
x zig initcc
```

利用可能な zig パッケージを一覧表示する

```sh
x zig pm la
```

build.zig.zon ファイルを YAML 形式で出力する

```sh
< build.zig.zon  x zig zon toyml
```

Zig コードを正規の形式に再フォーマットする

```sh
x zig fmt path/to/file.zig
```

カレントディレクトリのプロジェクトをコンパイルする

```sh
x zig build
```
## v0.12 を目標にする



このモジュールは v0.12 を目標に設計されており、それ以前のバージョンのサポートは終了します。主な理由は次のとおりです:


- 私たちの実用的な用途（主に Lua と LuaRocks によるサードパーティライブラリのコンパイルとインストール）では、v0.12 により macOS で起きていた v0.11 での一部のコンパイルエラーが解消されます。
- zig v0.11 と v0.12 ではサブコマンドのインターフェースに違いがあることに注意してください。zig は依然として活発に開発されており、現在の zig ユーザーはほぼ v0.12 へ移行する可能性が高いことから、設計目標はあえて v0.12 としました。
- 多くの zig プロジェクトが、安定したリリースではなく zig の master バージョンをそのまま使っていることを観測しました。
- Zig 0.12 自体にも多数の新機能が追加されています。詳細は [zig pkg](/ja/pkg/zig.md) にあります。



なお、このモジュールは v0.12 を対象にしていますが、x-cmd/pkg は v0.11 のダウンロードとインストールも引き続き用意しているため、そのまま使い続けることができます:


```sh
x env use zig=v0.11.0
zig run hi.zig          # 使い方はこれまでどおり
```



## 目標と現在の状況



このモジュールはまだ開発初期の段階にあり、現時点では x-cmd ライブラリを使って zig を次の 3 つの点で強化しています:


- Zig のコードをすばやく配置して実行できます:
  - ユーザーは `x hi.zig` を実行するだけで Zig ファイルを実行できます。
  - hub の利用者なら、hub に保存された Zig ファイルを `x {username}:hi.zig` で直接実行できます。hub については [hub](https://hub.x-cmd.com) を参照してください。
- Zig で C コンパイラの環境を再現する: `x zig initcc`。
- Zig のコマンド表示をより分かりやすくします:
  - `x zig zen`。
  - `x zig target`。



Zig への理解が深まるにつれて、Zig の機能をさらに強化し、Zig 開発者により良い開発体験を提供していきます。

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x zig pm](#x-zig-pm) | 一般的な Zig パッケージを探す |
| [x zig zon](#x-zig-zon) | build.zig.zon ファイルを YAML 形式で出力する |
| [x zig target](#x-zig-target) | 利用可能なコンパイルターゲットを一覧表示する |
| [x zig initcc](#x-zig-initcc) | C コンパイルを初期化する |
| [x zig zen](#x-zig-zen) | Zen of Zig を表示して終了する |
| [x zig help](#x-zig-help) | zig ネイティブコマンドのヘルプを表示する |
| [x zig build](#x-zig-build) | build.zig からプロジェクトをビルドする |
| [x zig fetch](#x-zig-fetch) | パッケージをグローバルキャッシュにコピーしてハッシュを表示する |
| [x zig init](#x-zig-init) | カレントディレクトリに Zig パッケージを初期化する |
| [x zig build-exe](#x-zig-build-exe) | ソースファイルまたはオブジェクトファイルから実行ファイルを作成する |
| [x zig build-lib](#x-zig-build-lib) | ソースファイルまたはオブジェクトファイルからライブラリを作成する |
| [x zig build-obj](#x-zig-build-obj) | ソースファイルまたはオブジェクトファイルからオブジェクトを作成する |
| [x zig test](#x-zig-test) | テストビルドを作成して実行する |
| [x zig run](#x-zig-run) | 実行ファイルを作成してすぐに実行する |
| [x zig ast-check](#x-zig-ast-check) | 任意のファイル群から単純なコンパイルエラーを探す |
| [x zig fmt](#x-zig-fmt) | Zig のソースコードを正規の形式に再フォーマットする |
| [x zig reduce](#x-zig-reduce) | バグ報告を最小化する |
| [x zig translate-c](#x-zig-translate-c) | C コードを Zig コードに変換する |
| [x zig ar](#x-zig-ar) | Zig をドロップインのアーカイブツールとして使う |
| [x zig cc](#x-zig-cc) | Zig をドロップインの C コンパイラとして使う |
| [x zig c++](#x-zig-c) | Zig をドロップインの C++ コンパイラとして使う |
| [x zig dlltool](#x-zig-dlltool) | Zig をドロップインの dlltool.exe として使う |
| [x zig lib](#x-zig-lib) | Zig をドロップインの lib.exe として使う |
| [x zig ranlib](#x-zig-ranlib) | Zig をドロップインの ranlib として使う |
| [x zig objcopy](#x-zig-objcopy) | Zig をドロップインの objcopy として使う |
| [x zig rc](#x-zig-rc) | Zig をドロップインの rc.exe として使う |
| [x zig env](#x-zig-env) | lib パス、std パス、キャッシュディレクトリ、バージョンを表示する |
| [x zig std](#x-zig-std) | ブラウザで標準ライブラリドキュメントを表示する |
| [x zig libc](#x-zig-libc) | ネイティブ libc のパスを表示または検証する |
| [x zig version](#x-zig-version) | バージョン番号を表示して終了する |


### x zig pm

一般的な Zig パッケージを探す


- **使用例**:

利用可能な zig パッケージを一覧表示する

```sh
x zig pm la
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x zig pm la](#x-zig-pm-la) | 利用可能なパッケージを一覧表示する |
| [x zig pm ls](#x-zig-pm-ls) | ローカルの build.zig.zon ファイルの情報を表示する |
| [x zig pm info](#x-zig-pm-info) | 指定したパッケージの情報を表示する |
| [x zig pm lsv](#x-zig-pm-lsv) | 指定したパッケージのバージョン情報を一覧表示する |


### x zig pm la

利用可能なパッケージを一覧表示する


- **使用方法**:

```sh
x zig pm la [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `-j`, `--json` | JSON 形式で出力する |
| `-c`, `--csv` | CSV 形式で出力する |
| `--app` | 利用可能なすべてのパッケージのリストを対話的に表示する |


### x zig pm ls

ローカルの build.zig.zon ファイルの情報を表示する


- **使用方法**:

```sh
x zig pm ls
```

### x zig pm info

指定したパッケージの情報を表示する


- **使用方法**:

```sh
x zig pm info [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | パッケージ名 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `-j`, `--json` | JSON 形式で出力する |
| `-y`, `--yml` | YAML 形式で出力する |


### x zig pm lsv

指定したパッケージのバージョン情報を一覧表示する


- **使用方法**:

```sh
x zig pm lsv
```

### x zig zon

build.zig.zon ファイルを YAML 形式で出力する


- **使用例**:

build.zig.zon ファイルを YAML 形式で出力する

```sh
< build.zig.zon  x zig zon toyml
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x zig zon tojson](#x-zig-zon-tojson) | JSON 形式に変換する |
| [x zig zon toyml](#x-zig-zon-toyml) | YAML 形式に変換する |


### x zig zon tojson

JSON 形式に変換する


- **使用方法**:

```sh
x zig zon tojson
```

### x zig zon toyml

YAML 形式に変換する


- **使用方法**:

```sh
x zig zon toyml
```

### x zig target

利用可能なコンパイルターゲットを一覧表示する


- **使用方法**:

```sh
x zig target|targets [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--nv` | インタラクティブ UI で表示する |
| `--json` | JSON 形式で出力する |
| `--yml` | YML 形式で出力する |


### x zig initcc

C コンパイルを初期化する


- **使用方法**:

```sh
x zig initcc
```

### x zig zen

Zen of Zig を表示して終了する


- **使用方法**:

```sh
x zig zen
```

### x zig help

zig ネイティブコマンドのヘルプを表示する


- **使用方法**:

```sh
x zig help
```

### x zig build

build.zig からプロジェクトをビルドする


- **使用方法**:

```sh
x zig build
```

### x zig fetch

パッケージをグローバルキャッシュにコピーしてハッシュを表示する


- **使用方法**:

```sh
x zig fetch|f
```

### x zig init

カレントディレクトリに Zig パッケージを初期化する


- **使用方法**:

```sh
x zig init
```

### x zig build-exe

ソースファイルまたはオブジェクトファイルから実行ファイルを作成する


- **使用方法**:

```sh
x zig build-exe
```

### x zig build-lib

ソースファイルまたはオブジェクトファイルからライブラリを作成する


- **使用方法**:

```sh
x zig build-lib
```

### x zig build-obj

ソースファイルまたはオブジェクトファイルからオブジェクトを作成する


- **使用方法**:

```sh
x zig build-obj
```

### x zig test

テストビルドを作成して実行する


- **使用方法**:

```sh
x zig test
```

### x zig run

実行ファイルを作成してすぐに実行する


- **使用方法**:

```sh
x zig run
```

### x zig ast-check

任意のファイル群から単純なコンパイルエラーを探す


- **使用方法**:

```sh
x zig ast-check
```

### x zig fmt

Zig のソースコードを正規の形式に再フォーマットする


- **使用方法**:

```sh
x zig fmt
```

### x zig reduce

バグ報告を最小化する


- **使用方法**:

```sh
x zig reduce
```

### x zig translate-c

C コードを Zig コードに変換する


- **使用方法**:

```sh
x zig translate-c
```

### x zig ar

Zig をドロップインのアーカイブツールとして使う


- **使用方法**:

```sh
x zig ar
```

### x zig cc

Zig をドロップインの C コンパイラとして使う


- **使用方法**:

```sh
x zig cc
```

### x zig c++

Zig をドロップインの C++ コンパイラとして使う


- **使用方法**:

```sh
x zig c++
```

### x zig dlltool

Zig をドロップインの dlltool.exe として使う


- **使用方法**:

```sh
x zig dlltool
```

### x zig lib

Zig をドロップインの lib.exe として使う


- **使用方法**:

```sh
x zig lib
```

### x zig ranlib

Zig をドロップインの ranlib として使う


- **使用方法**:

```sh
x zig ranlib
```

### x zig objcopy

Zig をドロップインの objcopy として使う


- **使用方法**:

```sh
x zig objcopy
```

### x zig rc

Zig をドロップインの rc.exe として使う


- **使用方法**:

```sh
x zig rc
```

### x zig env

lib パス、std パス、キャッシュディレクトリ、バージョンを表示する


- **使用方法**:

```sh
x zig env
```

### x zig std

ブラウザで標準ライブラリドキュメントを表示する


- **使用方法**:

```sh
x zig std
```

### x zig libc

ネイティブ libc のパスを表示または検証する


- **使用方法**:

```sh
x zig libc
```

### x zig version

バージョン番号を表示して終了する


- **使用方法**:

```sh
x zig version
```