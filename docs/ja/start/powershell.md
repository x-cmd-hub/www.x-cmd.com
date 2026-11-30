---
url: /ja/start/powershell.md
---

<h1 class="visually-hidden">PowerShell</h1>

## 概要

[PowerShell](https://learn.microsoft.com/en-us/powershell/scripting/overview?view=powershell-7.4) は、Microsoft のクロスプラットフォームなコマンドラインインターフェースとスクリプト言語の実行環境です。もともとシステム管理のために設計されたものですが、Windows、macOS、Linux に対応する汎用ツールへと進化しました。このページでは、Windows の PowerShell に x-cmd を組み込む方法を説明します。

## x-cmd のインストール

現在 `PowerShell` で x-cmd を使うには `Git-Bash` 経由で呼び出す必要があります。システムに Git Bash がインストールされ、Git Bash 環境に x-cmd が正しくインストールされていることを確認してください。

::::ol
:::li 方法 1: ワンライナーインストール (推奨)
次の PowerShell コマンドを実行すると、x-cmd が自動でダウンロード、インストール、設定まで行えます:

```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

このコマンドは必要なときに Git Bash と x-cmd を自動でダウンロードし、`x pwsh --setup` を実行して設定を完了します。
:::

:::li 方法 2: Git Bash での手動設定
Git Bash で実行します:

```bash
x pwsh --setup
```
:::
::::

:::info 重要: PowerShell の実行ポリシー
PowerShell の既定の実行ポリシーが Restricted になっている場合、スクリプト (設定ファイルを含む) を一切実行できず、x-cmd が正しく動作しません。

現在の実行ポリシーは `Get-ExecutionPolicy -List` で確認できます。信頼できる情報源からのスクリプトを実行できるようにするため、`Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` で実行ポリシーを設定することを推奨します。

詳しくは [PowerShell Execution Policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.4) と [Set-ExecutionPolicy のドキュメント](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy?view=powershell-7.4) を参照してください。
:::

## テーマのカスタマイズ

[x-cmd theme](/ja/mod/theme.md) は POSIX シェルしか対応していませんが、[Oh My Posh](https://ohmyposh.dev/) と [starship](https://starship.rs) を使えば、PowerShell でも印象的な視覚効果を得られます:

```bash
x starship
```

```bash
x ohmyposh
```

x-cmd の [ohmyposh](/ja/mod/ohmyposh.md) モジュールと [starship](/ja/mod/starship.md) モジュールは、テーマのプレビューと統一された操作コマンドを提供します。インストールして有効化すれば、PowerShell の起動時にテーマが自動的に読み込まれ、追加の設定は不要です。

## `x pwsh --setup` の仕組み

`x pwsh --setup` は次の内容を PowerShell のプロファイルに追加します:

```powershell
if (Test-Path "$Home\.x-cmd.root\local\data\pwsh\_index.ps1") { Set-ExecutionPolicy Bypass -Scope Process; . "$Home\.x-cmd.root\local\data\pwsh\_index.ps1" };  # x-cmd を起動する。
```

このコードは PowerShell の起動時に `_index.ps1` ファイルを自動的に読み込みます。詳細は [`x pwsh setup` のコード](https://github.com/x-cmd/x-cmd/blob/main/mod/pwsh/lib/__setup#L4) と [x-cmd のソース](https://github.com/x-cmd/x-cmd/blob/main/mod/pwsh/lib/rc/_index.ps1) を参照してください。

:::info
`Set-ExecutionPolicy Bypass -Scope Process` は現在のプロセスの権限レベルを `Bypass` に設定し、スクリプトが滞りなく実行されるようにします。
:::

## FAQ

:::details 設定に関する推奨 {open}
x-cmd で fzf や asdf のような他のツールをインストールした場合、ツールごとの要件に応じてプロファイルファイルに追加の設定が必要になることがあります。独自の設定コードは x-cmd の起動コードの**後**に追加してください。
:::

:::details @ コマンドを使う {open}
PowerShell では `@` に特殊な意味があるため、`@gpt`、`@gemini` などの一部コマンドは PowerShell 環境では `a:gpt`、`a:gemini` に変更されています。
:::

何か質問があれば、[x-cmd のソースリポジトリ](https://github.com/x-cmd/x-cmd)で[フィードバック](/ja/start/community.md)を送ってください。
