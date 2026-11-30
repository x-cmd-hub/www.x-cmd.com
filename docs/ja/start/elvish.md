---
url: /ja/start/elvish.md
---

<h1 class="visually-hidden">Elvish</h1>

## 概要

Elvish は Go で書かれた現代的なシェルで、コマンドライン上で複雑なデータ処理と対話的な操作を行いたい人に向いています。x-cmd ツールセットは Elvish と連携し、その機能とユーザー体験をさらに高めます。

## x-cmd のインストール

::::ol
:::li curl を使う
```sh
curl https://get.x-cmd.com | sh
elvish
```
:::

:::li wget を使う
```sh
wget -O- https://get.x-cmd.com | sh
elvish
```
:::

:::li 既存の x-cmd を有効化する
すでに x-cmd をインストール済みでも、Elvish でコマンドが見つからない場合:

```sh
sh -c '. "$HOME/.x-cmd.root/X"; x upgrade latest; x elv --setup'
elvish
```
:::
::::

:::info インストール時に出ることがあるエラー
インストール中に次のエラーを見ることがあります:

```sh
sh: Cannot set tty process group (No such process)
```

これは `sh -i` にパイプで渡したコマンドと併用した場合に起きます。`sh -i` は対話のために制御端末 (tty) を取得できないためです。通常のシェルの挙動であり、x-cmd のインストールや動作には影響しません。無視して構いません。
:::

## `x elv --setup` が rc.elv に加える変更

`x elv --setup` を実行すると、次の処理が行われます:

1. 2 つのモジュール [x.elv](https://github.com/x-cmd/x-cmd/blob/main/mod/elv/lib/rc/x.elv) と [a.elv](https://github.com/x-cmd/x-cmd/blob/main/mod/elv/lib/rc/a.elv) を `$HOME/.config/elvish/lib` に追加する
2. `$HOME/.config/elvish/rc.elv` にこれらモジュールを起動時に有効化する行を追加する

### 有効化コード

```sh
use os; if (os:is-regular $E:HOME/.config/elvish/lib/x.elv) { use x; x:init; }     # boot up x-cmd in Elvish.
```

- コードの挿入は [elv モジュールのコード](https://github.com/x-cmd/x-cmd/blob/4564500d90cb213e5c914d1bf05aef48159ce29d/mod/elv/lib/__setup#L57)が行います
- 末尾に識別のコメント `# boot up x-cmd in Elvish.` が付きます
- 目的: 拡張された関数を読み込み、PATH にエントリを追加すること
- 方針: rc.elv から削除するコードを最小限に抑え、ユーザーの設定を誤って消さないこと

:::tip 設定のヒント
x-cmd でインストールしたツール (starship や asdf など) で、`rc.elv` での設定が必要な場合は、設定コードを x-cmd の有効化コードの**後**に置いてください。
:::

## FAQ

:::details サポート状況 {open}
1. **pixi によるインストールと自動有効化に対応**

2. **@ 始まりのエイリアスへの対応**
   - @ 始まりのエイリアスは主に LLM 系モジュール (chat モジュールの @gpt、@gemini、writer モジュールの @zh、@en) で使われます
   - Elvish は @ 始まりのエイリアスに対応していないため、writer モジュールのエイリアスは代わりに `a:en` と `a:zh` として提供されています
   - `a:` の方式はモジュールのラップに既に使われているため、writer はすべての言語エイリアスを直接有効化します (他のシェルはシステムの言語に応じて有効化します)
   - 現在、Elvish では `x boot alias disable [chat|writer]` によって起動時に読み込まれるエイリアスを無効化できません

**注意**: 上記のサポートは現在 Beta 段階です。
:::
