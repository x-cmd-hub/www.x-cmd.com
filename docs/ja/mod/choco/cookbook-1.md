---
url: /ja/mod/choco/cookbook-1.md
---

# x choco - Chocolatey で Windows パッケージ管理を簡素化

## はじめに

`x choco` モジュールは Windows システムの開発者や管理者向けに設計されたコマンドラインツールです。強力なパッケージマネージャー Chocolatey を利用し、Windows ソフトウェアの導入・更新・削除を簡素化します。`x choco` は PowerShell に切り替える必要はなく、WSL2 や Git Bash などの環境でもそのまま動きます。


## 主な機能

`x choco` には次のような主な機能があります：

::::ul

::: li **パッケージのインストール**
`install` を使うと、Chocolatey のフィードにあるパッケージでも、ローカルの `nuspec` / `nupkg` ファイルでも導入できます。

```bash
# Chocolatey のソースからパッケージをインストール
x choco install <package_name>

# ローカルの nuspec ファイルからインストール
x choco install <path/to/nuspec>

# ローカルの nupkg ファイルからインストール
x choco install <path/to/nupkg>
```
:::

::: li **アンインストール**
`uninstall` で、1 つまたは複数のパッケージを削除します（`all` も使えますが注意が必要です）。

```bash
# 単一のパッケージをアンインストール
x choco uninstall <package_name>

# 複数のパッケージをアンインストール
x choco uninstall <package_name1> <package_name2> ...

# すべてのパッケージをアンインストール（注意して使ってください！）
x choco uninstall all
```
:::

::: li **プロキシ設定**
`x choco proxy` は、制限のあるネットワーク向けに HTTP/HTTPS プロキシを設定します。

```bash
# プロキシを設定（例）
x choco proxy --http-proxy http://your_proxy:port --https-proxy http://your_proxy:port
```
:::

::: li **管理者権限での実行**
Chocolatey の操作を管理者権限で実行する必要があるときは `x choco admin` を使います。

```bash
# 管理者権限でパッケージをインストール
x choco admin install <package_name>
```
:::

::: li **ネイティブの `choco` へのパススルー**
`x choco -- <choco_command>` は公式の Chocolatey CLI にそのまま委ね、すべての機能を利用できます。

```bash
# ネイティブの choco search コマンドを実行
x choco -- search <keyword>
```
:::

::::


## 高度な使い方

### 設定ファイル

（このセクションには設定ファイルの説明を補完できます。デフォルトソースの設定方法とか、異なる環境向けに複数の設定ファイルを管理する方法とか。）


### 補完候補の表示

`x choco` はコマンドの補完機能を提供しており、コマンドやパラメータを素早く入力できます。（このセクションには補完候補を有効にする手順を補完できます。）


## 使用例

`x choco` の使用例をいくつか挙げます：

::::ul

::: li Git をインストール

```bash
x choco install git
```
:::

::: li Node.js をアンインストール

```bash
x choco uninstall nodejs
```
:::

::: li "python" を含むパッケージを検索

```bash
x choco -- search python
```
:::

::: li 管理者権限で Chocolatey を更新

```bash
x choco admin upgrade chocolatey
```
:::

::::


## まとめ

`x choco` モジュールは Chocolatey の使い方を単純化することで、Windows システムのパッケージ管理の効率を大きく向上させます。扱いやすく高性能で、Windows の開発者やシステム管理者に理想的です。詳しくは [https://x-cmd.com](https://x-cmd.com) をご覧ください。
