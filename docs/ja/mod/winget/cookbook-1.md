---
url: /ja/mod/winget/cookbook-1.md
---

# x winget - 効率的な Windows パッケージマネージャー

## はじめに

`x winget` モジュールは、Windows 上の開発者やシステム管理者向けに効率的なパッケージ管理を提供します。WSL2 や Git Bash のようなターミナルで動作するので、PowerShell を開かずに `winget` コマンドラインツールで Windows のプログラムをインストール、更新、アンインストールできます。`x winget` は Windows のパッケージ管理ワークフローを簡素化し、効率を上げ、開発作業にさらに集中できるようにします。

## 主な機能

`x winget` には次の主な機能が備わっています:

::::ul
:::li シームレスな統合
WSL2 や Git Bash のターミナルで winget コマンドをそのまま使えて、ターミナルを切り替える必要がありません
:::

:::li winget コマンドとの統合
winget コマンドを直接呼び出し、ソフトウェアのインストール、更新、アンインストールを手早く行えます
:::

:::li ミラーソースの設定
中国本土のユーザー向けにミラーソースの設定を内蔵しており、USTC などの国内ミラーへワンクリックで切り替えてダウンロード速度を稼げます
:::

:::li 強力な自動補完
コマンドとパラメータの強力な自動補完を提供し、使いやすさを上げます
:::

:::li プロキシ設定
ネットワークが制限された環境向けにプロキシサーバーの設定に対応しています
:::

:::li 検索機能
ソフトウェア情報を調べるための DuckDuckGo 検索を統合しています。2 つの検索モードを用意しています:
- `x winget : <keyword>`: learn.microsoft.com と github.com/microsoft/winget-pkgs でキーワードを検索します
- `x winget :: <keyword>`: DuckDuckGo と AI モジュールを使い、検索結果を要約して絞り込みます
:::
::::

## クイックスタート

### ソフトウェアをインストールする

`install` または `add` コマンドでソフトウェアをインストールします:

```bash
x winget install 7zip
```

`winget` を使って 7-Zip がインストールされます。`-i` または `--installed` パラメータを付けるとインストール済みのソフトウェアを、`-a` または `--all` パラメータを付けると利用可能なソフトウェアをすべて一覧表示できます。

### ミラーソースを管理する

`mirror` コマンドで `winget` のミラーソースを管理します:

- USTC のミラーソースを設定します:

```bash
x winget mirror set ustc
```

- 利用可能なミラーソースを一覧表示します:

```bash
x winget mirror ls
```

- 現在のミラーソースを表示します:

```bash
x winget mirror current
```

- ミラーソースを解除します:

```bash
x winget mirror unset ustc  # USTC ミラーを解除
x winget mirror unset all   # すべてのミラーソースを強制的にリセット
```

### プロキシを設定する

`proxy` コマンドで `winget` のプロキシを設定します:

- プロキシを設定します:

```bash
x winget proxy use http://127.0.0.1:8080
```

- 一時的なプロキシを設定します (現在のシェルだけで有効):

```bash
x winget proxy try http://127.0.0.1:8080
```

### インストール済みのソフトウェアを一覧表示する

`ls` または `list` コマンドでインストール済みのソフトウェアを一覧表示します:

```bash
x winget ls
x winget ls -i # x winget ls --installed と同じ
```

`la` コマンドで利用可能なソフトウェアをすべて一覧表示します:

```bash
x winget la
```

### DuckDuckGo 検索を使う

`:` または `::` コマンドで DuckDuckGo を使って検索します:

- シンプルな検索:

```bash
x winget : 7zip
```

- AI を活用した検索:

```bash
x winget :: "winget source"
```

### ネイティブの winget コマンドを実行する

`--` を付けるとネイティブの `winget` コマンドを実行できます:

```bash
x winget -- search notepad++
```

## まとめ

`x winget` モジュールは、Windows パッケージを管理するためのシンプルで強力なインターフェースを提供します。これらの機能により、Windows システム上のソフトウェアをより効率的に管理できます。詳細については [https://x-cmd.com](https://x-cmd.com) をご覧ください。
