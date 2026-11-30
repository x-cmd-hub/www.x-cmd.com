---
url: /ja/start/nushell.md
---

<h1 class="visually-hidden">Nushell</h1>

## 概要

Nushell は Rust 製のシェルで、モダンなユーザーインターフェースと強力なデータ処理機能を備えています。x-cmd ツールセットは Nushell と連携し、その機能とユーザー体験をさらに高めます。

## x-cmd のインストール

::::ol
:::li ワンラインインストール
curl か wget を使って x-cmd をダウンロードし、Nushell にインストールします:

```bash
curl https://get.x-cmd.com | sh
```

または

```bash
wget -O- https://get.x-cmd.com | sh
```
:::

:::li 既存の x-cmd を有効化する
すでに x-cmd をインストール済みでも、Nushell でコマンドが見つからない場合:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x nu --setup'
nu
```
:::
::::

## テーマのカスタマイズ

x-cmd の [theme モジュール](/ja/mod/theme.md) は POSIX シェルしかサポートしませんが、ohmyposh や starship のテーマは x-cmd 経由で問題なく使えます:

```bash
x starship
```

```bash
x ohmyposh
```

x-cmd には専用の [starship モジュール](/ja/mod/starship.md) と [ohmyposh モジュール](/ja/mod/ohmyposh.md) があり、自動インストール、設定、テーマのプレビュー機能を提供します。テーマを操作する統一されたコマンドで、お好みのテーマを手軽に設定できます。

## `x nu --setup` の仕組み

`x nu --setup` を実行すると、`$HOME/.config/nushell/env.nu` に起動用の 1 行が追加されます:

```
const ___X_CMD_ROOT = '$HOME/.x-cmd.root'; source $"($___X_CMD_ROOT)/local/data/nu/rc.nu"; # boot up x-cmd
```

この行は次の役割を持ちます:
- 拡張された関数を読み込む
- PATH にエントリを追加する
- 末尾に識別のコメント `# boot up x-cmd.` を付ける

:::tip 設定のヒント
x-cmd でインストールしたツール (starship や asdf など) で、env.nu での有効化や設定が必要な場合は、設定コードを x-cmd の有効化コードの**後**に置いてください。
:::

## FAQ

:::details サポート状況 {open}
1. **pixi によるインストールと自動有効化に対応**

2. **@ 始まりのエイリアスへの対応**
   - @ 始まりのエイリアスは主に LLM 系モジュール (chat モジュールの @gpt、@gemini、@o、writer モジュールの @zh、@en) で使われます
   - Nushell は @ 始まりのエイリアスに対応していないため、writer モジュールのエイリアスは代わりに `a:en` と `a:zh` として提供されています
   - 現在、Nushell では `x boot alias disable [c|xx|xw|xd|xg|xp|co|coco|chat|writer]` によって起動時に読み込まれるエイリアスを無効化できません

**注意**: 上記のサポートは現在 Beta 段階です。
:::

:::details 現在の問題 {open}
**パイプの問題**: x コマンドを関数で包んで Nushell の環境変数を参照しようとすると、パイプの扱いと検出が難しくなります。そのため現在の x コマンドは環境変数を無効化し、ファイル経由の受け渡しに切り替えてパイプが正しく動くようにしています。
:::
