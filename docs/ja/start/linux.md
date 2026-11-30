---
url: /ja/start/linux.md
---

# Linux と macOS

🎯 このドキュメントでは、`macOS` システムや `Ubuntu`、`Debian`、`Fedora`、`Alpine` などの Linux ディストリビューションに `x-cmd` をインストールする方法を説明します。

インストールが完了したら、[クイックスタート](/ja/start/get-started.md) を読んでください ~ このガイドでは、自動補完、テーマ設定、モジュール管理、パッケージ管理など、x-cmd の主要機能をすばやく習得できます。

## POSIX シェルでのインストール

POSIX 互換シェル (`bash`、`zsh`、`ash`、`dash` など) を使っている場合は、次のコマンドを直接実行すればインストールできます。

::: code-group

```sh [curl]
eval "$(curl https://get.x-cmd.com)"
```

```sh [wget]
eval "$(wget -O- https://get.x-cmd.com)"
```

:::

## POSIX 以外のシェルでのインストール

### おすすめの方法

まずシステムシェル (bash など) に x-cmd をインストールし、その後で対象の POSIX 以外のシェルのサポートを有効にするのがおすすめです:

```bash
# まず x-cmd をインストールする
eval "$(curl https://get.x-cmd.com)"

# fish のサポートを有効にする
x fish --setup

# rc ファイルを読み直すため fish を開き直す
fish
```

### POSIX 以外のシェルへの直接インストール

```bash
## x-cmd をインストールする
curl https://get.x-cmd.com | sh -i

## fish シェルの x-cmd サポートを有効にする
~/.x-cmd.root/bin/x-cmd fish --setup
```

### 関連するシェルのドキュメント

- [fish](/ja/start/fish.md)
- [elvish](/ja/start/elvish.md)
- [nushell](/ja/start/nushell.md)
- [xonsh](/ja/start/xonsh.md)
- [tcsh](/ja/start/tcsh.md)

## Linux コンテナ環境でのインストール

`CentOS`、`Fedora`、および `curl` や `wget` がプリインストールされている Linux ディストリビューションでは、上記の方法をそのまま使えます。

### 軽量コンテナ環境での特別な対応

一部の軽量 Linux コンテナには必要なツールが入っていません:

- `Debian` ベースのコンテナ (たとえば `Debian`、`Ubuntu`) は通常 `wget` と `curl` を同梱していません
- `Alpine` コンテナには `wget` が組み込まれていますが、古いバージョンでは `https` に対応していないことがあります

そこで `docker cp` を利用したインストール方法を提供しています:

```bash
# 方法 1: 新しいコンテナを起動して x-cmd をインストール
x docker run -x -it <container name or id>

# 方法 2: 既存のコンテナに x-cmd をインストール
x docker setup <container name or id>
```

- 参考: [docker モジュール](/ja/mod/docker.md)

## SSH 経由でのインストール

:::warning
TODO: 追加予定
:::
