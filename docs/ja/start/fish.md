---
url: /ja/start/fish.md
---

<h1 class="visually-hidden">fish</h1>

## 概要

fish (Friendly Interactive Shell) は親しみやすく賢いコマンドラインシェルです。x-cmd ツールセットは fish と連携し、コマンドラインでの作業をさらに楽しく、かつ効率的にします。

## x-cmd のインストール

::::ol
:::li ワンラインインストール
curl か wget でインストールします:

```bash
curl https://get.x-cmd.com | sh
```

または

```bash
wget -O- https://get.x-cmd.com | sh
```
:::

:::li 起動時の自動読み込み
起動時に x-cmd を自動で読み込むよう fish を設定します:

```bash
~/.x-cmd.root/bin/x-cmd fish --setup
```

現在のシェル (bash など) で x コマンドがすでに使える場合はこちらが使えます:

```bash
x fish --setup
```
:::
::::

:::info ヒント
- fish がインストールされていない場合、`x fish` が最新の安定版をダウンロードして起動してくれます
- `x fish` はシステムにインストール済みの fish を優先します。見つからない場合は自動的にダウンロードします
:::

## テーマのカスタマイズ

x-cmd の [theme モジュール](/ja/mod/theme.md) は POSIX シェルしかサポートしませんが、ohmyposh や starship のテーマは x-cmd 経由で使えます:

```bash
x starship
```

```bash
x ohmyposh
```

x-cmd には専用の [starship モジュール](/ja/mod/starship.md) と [ohmyposh モジュール](/ja/mod/ohmyposh.md) があり、自動インストール、設定、テーマのプレビュー機能を提供します。

:::info 重要な注意
- テーマを設定すると、fish は x-cmd とともに起動する時に自動で読み込みます。手動での設定は不要です
- ohmyposh は 3.3 より前の fish バージョンへのサポートが限定的です。3.3 以降へのアップグレードを推奨するか、starship を使ってください
:::

## スマートな補完

x-cmd を起動すると、fish のコマンド補完機能が自動的に有効になります。

## `x fish --setup` の仕組み

fish は既定で `$HOME/.config/fish/config.fish` を読み込みます。`x fish --setup` はこのファイルの先頭に次の行を追加します:

```fish
test ! -e "$HOME/.x-cmd.root/local/data/fish/rc.fish" || source "$HOME/.x-cmd.root/local/data/fish/rc.fish"  # boot up x-cmd.
```

あわせて `$HOME/.x-cmd.root/local/data/fish/rc.fish` ファイルも初期化します。ソースコードは [x-cmd リポジトリ](https://github.com/x-cmd/x-cmd/blob/main/mod/fish/lib/rc/rc.fish) で確認できます。

## `x fish`: fish スクリプトの実行

fish を事前にインストールしていなくても、`x fish` を使って fish スクリプトをダウンロードして実行できます:

```bash
x fish                  # 対話的な fish シェル

x hi.fish               # カレントディレクトリの hi.fish を実行
x fish hi.fish          # 同じ動作のコマンド

x ljh:hi.fish           # x-cmd ハブで作者 ljh が共有しているスクリプトを実行
x fish ljh:hi.fish      # 同じ動作のコマンド
```

[x-cmd ハブサービス](https://hub.x-cmd.com) の詳しくは [hub モジュールのドキュメント](/ja/mod/hub.md) を参照してください。

## fish スクリプトで x-cmd を使う

### x-cmd がすでにインストールされている場合

環境に x-cmd がすでにインストール済みなら、`x fish` でスクリプトを実行できます:

```fish
# v0.5.10 以降に対応
source $HOME/.x-cmd.root/boot/rc.fish

# スクリプト内で x コマンドが使えます
```

**注意:**
- 他のシェルと違って、fish はスクリプト実行時 (非対話モード) に `config.fish` を既定で読み込みます
- 読み込みさせないには `--no-config` または `-N` フラグを使います

### x-cmd をその場でインストールする

fish スクリプトの中で必要に応じて x-cmd をインストールします (curl か wget がインストールされていることを確認してください):

```fish
test -f "$HOME/.x-cmd.root/X" || ! command -v curl || curl https://get.x-cmd.com | sh
test -f "$HOME/.x-cmd.root/X" || ! command -v wget || wget -O- https://get.x-cmd.com | sh

# v0.5.10 以降に対応
source $HOME/.x-cmd.root/boot/rc.fish
# スクリプト内で x コマンドが使えます
```

ご不明な点があれば、[x-cmd ソースリポジトリ](https://github.com/x-cmd/x-cmd) で[フィードバックを送ってください](/ja/start/community.md)。
