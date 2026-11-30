---
url: /ja/mod/ohmyposh/cookbook-1.md
---

# x ohmyposh - ターミナル装飾

## ターミナルテーマの対話的なプレビュー

`x ohmyposh` は [oh-my-posh](https://ohmyposh.dev) のための拡張モジュールです。次のコマンドを実行するだけで、複数のターミナルテーマをプレビューできる対話的なアプリが開きます。

```sh
x ohmyposh
```

![x ohmyposh](/ja/image/mod/ohmyposh.1_1.webp)

::: tip
対話的なアプリでは、左側にテーマ名、右側にテーマの適用スタイルが表示されます。テーマを選んで Enter キーを押すと、そのターミナルテーマを使うことができます
:::

## 現在使っているテーマを見る

次のコマンドで、現在使っているターミナルテーマを確認できます:
```sh
x ohmyposh current
```

![x ohmyposh current](/ja/image/mod/ohmyposh.1_2.webp)

## テーマを設定する

`x ohmyposh` モジュールには `120+` 個の組み込みターミナルテーマがあります。`x ohmyposh ls` コマンドですべてのテーマを確認できます。

ターミナルテーマを変えたいときは、`x ohmyposh use` コマンドでグローバル環境に新しいテーマを適用します:

```sh
x ohmyposh use montys
x ohmyposh use half-life
```

## 環境ごとに違うテーマを使う

`x ohmyposh` は環境ごとに異なるターミナルテーマを指定できるので、どの環境にいるかを見分けやすくなります。

```sh
# VSCode ターミナル環境で half-life テーマを使う
x ohmyposh use --vscode half-life

# Windows Terminal 環境で blueish テーマを使う
x ohmyposh use --windows blueish
```

Shell 環境ごとに違うテーマを設定することもできます。
```sh
# PowerShell 環境で 'montys' テーマを使う
x ohmyposh use --shell powershell montys

# Fish Shell 環境で 'half-life' テーマを使う
x ohmyposh use --shell fish half-life
```

## ターミナルテーマをカスタマイズする

`x ohmyposh` モジュールはユーザー定義のターミナルテーマに対応しています。自分で作成したターミナルテーマを `x ohmyposh use` コマンドで適用できます。

```sh
x ohmyposh use /path/to/my-theme.json
```

::: info
x ohmyposh は JSON 形式のカスタムテーマファイルに対応しています
:::

---
[詳細] ohmyposh モジュールについてもっと詳しく知りたい場合は、x-cmd 公式サイト - x-cmd.com/mod/ohmyposh をご覧ください
