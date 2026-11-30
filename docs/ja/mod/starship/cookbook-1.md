---
url: /ja/mod/starship/cookbook-1.md
---

# x starship - ターミナルを美しくする

## ターミナルテーマの対話式プレビュー

`x starship` は [starship](https://starship.rs) のための拡張モジュールです。次のコマンドを実行するだけで、複数のターミナルテーマを確認できる対話式の APP が開きます。

```sh
x starship
```

![x starship](/ja/image/mod/starship.1_1.webp)

::: tip
対話式の APP では、左側にテーマ名が、右側にテーマの見た目が表示されます。Enter で選択すると、そのターミナルテーマを使うことができます
:::

## 現在使っているテーマを表示する

次のコマンドで、現在使っているターミナルテーマを確認できます:

```sh
x starship current
```

![x starship current](/ja/image/mod/starship.1_2.webp)

## テーマを設定する

`x starship` モジュールには複数の組み込みターミナルテーマがあります。`x starship ls` コマンドで、使えるテーマをすべて確認できます。

ターミナルテーマを変えたい場合は、`x starship use` コマンドでグローバルに新しいテーマを適用します:

```sh
x starship use gruvbox-rainbow
x starship use pastel-powerline
```

## 環境ごとに違うテーマを使う

`x starship` は、ターミナル環境ごとに異なるテーマを指定できます。環境を見分けやすくなります。

```sh
# VSCode ターミナル環境に jetpack テーマを設定
x starship use --vscode jetpack

# Windows Terminal 環境に pastel-powerline テーマを設定
x starship use --windows pastel-powerline
```

シェル環境ごとに違うテーマを設定することもできます。

```sh
# PowerShell 環境に 'pastel-powerline' テーマを設定
x starship use --shell powershell pastel-powerline

# Fish Shell 環境に 'jetpack' テーマを設定
x starship use --shell fish jetpack
```

## ターミナルテーマをカスタマイズする

`x starship` モジュールは、利用者が自分でカスタマイズしたターミナルテーマに対応しています。独自のターミナルテーマを作って、`x starship use` コマンドで適用できます。

```sh
x starship use /path/to/my-theme.json
```

::: info
x starship は JSON 形式の自作テーマファイルに対応しています
:::

---
[その他] starship モジュールについて詳しくは、x-cmd の公式サイト - x-cmd.com/mod/starship をご覧ください
