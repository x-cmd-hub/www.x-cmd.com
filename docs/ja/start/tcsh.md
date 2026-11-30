---
url: /ja/start/tcsh.md
---

<h1 class="visually-hidden">tcsh</h1>

## 概要

tcsh は、プログラム可能なコマンドライン補完やコマンドライン編集などを備えた C シェルです。x-cmd ツールキットは tcsh と連携し、その機能と操作性を向上させます。

## x-cmd のインストール

::::ol
:::li curl を使う
curl を使って tcsh に x-cmd をダウンロードしてインストールします:

```sh
curl https://get.x-cmd.com | sh
tcsh
```
:::

:::li wget を使う
wget を使って tcsh に x-cmd をダウンロードしてインストールします:

```sh
wget -O- https://get.x-cmd.com | sh
tcsh
```
:::

:::li 既存の x-cmd を有効にする
x-cmd はすでにインストール済みでも、tcsh でコマンドが見つからない場合は、次のコマンドを実行して有効にします:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x tcsh --setup'
tcsh
```
:::
::::

## FAQ

:::details サポート状況 {open}
**サポートされるシステム/環境**: Linux、MacOS、WSL、Cygwin、MSYS2 (Gitbash など)

**x-cmd が提供するツール**:
- [よく使うコマンドのラッパー](/ja/mod/zuz.md): cd、ip、ps、tar、apt、brew など。ネイティブのコマンドより賢く動きます
- [軽量なパッケージ管理](/ja/pkg/.md): shell と awk で実装され、よく使うソフトウェアを手早く入手できます
- [実用的なサイト CLI](/ja/mod/cht.md): github.com、cht.sh などの API ラッパー
- [AI ツール](/ja/mod/openai.md): ChatGPT/Gemini/Jina.ai などの CLI

**注意**: 上記のサポートは現在ベータ版です.
:::
