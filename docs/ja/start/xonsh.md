---
url: /ja/start/xonsh.md
---

<h1 class="visually-hidden">Xonsh</h1>

## 概要

xonsh は Python 製のシェルで、コマンドライン上で Python のコマンドとシェルコマンドを混ぜて使えるようにしたものです。x-cmd ツールセットは xonsh と連携し、その機能とユーザー体験をさらに高めます。

## x-cmd のインストール

::::ol
:::li curl を使う
```sh
curl https://get.x-cmd.com | sh
xonsh
```
:::

:::li wget を使う
```sh
wget -O- https://get.x-cmd.com | sh
xonsh
```
:::

:::li 既存の x-cmd を有効化する
すでに x-cmd をインストール済みでも、xonsh でコマンドが見つからない場合:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x onsh --setup'
xonsh
```
:::
::::

## `x onsh --setup` が .xonshrc に加える変更

`x onsh --setup` を実行すると、xonsh の起動時に [x-cmd xonshrc](https://github.com/x-cmd/x-cmd/blob/main/mod/onsh/lib/rc/xonshrc) モジュールを有効化するための起動行が `$HOME/.xonshrc` に追加されます。

### 有効化コード

```
test -e "$HOME/.x-cmd.root/local/data/xonsh/xonshrc" && source "$HOME/.x-cmd.root/local/data/xonsh/xonshrc" # boot up x-cmd.
```

- 末尾に識別のコメント `# boot up x-cmd.` が付きます
- 目的: 拡張された関数を読み込み、PATH にエントリを追加すること
- 方針: .xonshrc から削除するコードを最小限に抑え、ユーザーの設定が失われないようにすること

:::tip 設定のヒント
x-cmd でインストールしたツール (starship や asdf など) で、.xonshrc での有効化や設定が必要な場合は、設定コードを x-cmd の有効化コードの**後**に置いてください。
:::

## FAQ

:::details サポート状況 {open}
**対応システム/環境:** Linux、MacOS、WSL、Cygwin、MSYS2 (Gitbash など)

**x-cmd が提供するツール:**
- [よく使うコマンドのラッパー](/ja/mod/zuz.md): cd、ip、ps、tar、apt、brew など。ネイティブのコマンドより賢く動きます
- [軽量なパッケージ管理](/ja/pkg/.md): shell と awk で実装され、よく使うソフトウェアを手早く入手できます
- [便利なウェブサイト CLI](/ja/mod/cht.md): github.com、cht.sh などの API ラッパー
- [AI ツール](/ja/mod/openai.md): ChatGPT/Gemini/Jina.ai などの CLI

**注意**: 上記のサポートは現在 Beta 段階です。
:::

:::details 現在の問題 {open}
1. **@ コマンドの呼び出しの問題**

   xonsh では `@<name>` はアノテーションとして解釈されます。引数を渡さない場合 (たとえば `@gemini`)、xonsh はデコレートされた関数が渡されるのを待ちます。`;` を入力すればこれを避けられます (例: `@gemini ;`)。

2. **パイプの問題**

   xonsh の環境変数を参照するために x コマンドを関数で包むと、パイプの扱いと検出が難しくなります。そのため現在の x コマンドは環境変数を無効化し、ファイル経由の受け渡しに切り替えてパイプが正しく動くようにしています。
:::
