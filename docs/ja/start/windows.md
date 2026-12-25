---
url: /ja/start/windows.md
---

# Windows システムで x-cmd をインストールして使う

🎯 このドキュメントでは、Windows システムの `WSL`、`Git-Bash`、`Cygwin`、`Mingw` 環境で `x-cmd` をインストールして使う方法を説明します。

## x-cmd をインストールする

:::::ol
::::li 方法 1: シェルスクリプトでのインストール (コマンドライン利用者向け)
WSL、Git-Bash (Git-For-Windows)、Cygwin、MinGw 環境に適しています。インストール方法は [Linux でのインストール](/ja/start/linux.md) と同じです:

::: code-group

```bash [curl]
eval "$(curl https://get.x-cmd.com)"
```

```bash [wget]
eval "$(wget -O- https://get.x-cmd.com)"
```

:::

:::tip
- `x-cmd` は `WSL1` でも動きますが、`WSL1` の開発は停滞しており、PKG システムも `WSL1` に対応していません。`WSL2` の使用を推奨します
- `x-cmd` は `Git-Bash` 向けに性能最適化されていますが、その仕組みのため `WSL2` と比べて依然として性能差があります
:::
::::

::::li 方法 2: `x-cmd.bat` スクリプトでのインストール (コマンドライン初心者向け)
[`x-cmd.bat`](https://get.x-cmd.com/x-cmd.bat) は Windows ユーザー向けに特別に用意されたバッチスクリプトで、管理者権限は不要です:

1. [`x-cmd.bat` をダウンロード](https://get.x-cmd.com/x-cmd.bat)
2. ダブルクリックして実行し、インストールが完了するまで待ちます。インストールが終わるとコマンドラインが自動的に開きます
3. 最初のインストール後は `x-cmd.bat` をクイックランチャーとして使えます。デスクトップに置いておくのがおすすめです

<video id="video" controls preload>
  <source id="mp4" src="/image/start/x-bat-install.mp4" type="video/mp4">
</video>

:::info Windows SmartScreen の警告について
- Windows SmartScreen は不明な配信元からの内容をブロックします。これはセキュリティの仕組みです
- x-cmd 公式サイト (HTTPS) から入手する `x-cmd.bat` のソースコードは [GitHub](https://github.com/x-cmd/get/blob/main/x-cmd.bat) で公開されています
- Windows SmartScreen の認定を目指していますが、現時点ではブロックを回避するために手動での許可が必要です
:::
::::

::::li 方法 3: PowerShell スクリプトでのインストール (PowerShell 利用者向け)
```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

このスクリプトは `x-cmd.bat` を自動的にダウンロードしてインストールを実行し、`x pwsh --setup` を設定します。

:::warning 実行ポリシー
- PowerShell スクリプトを実行するには、実行ポリシーを調整する必要があるかもしれません:
- 現在のポリシーを確認する: `Get-ExecutionPolicy -List`
- スクリプトの実行を許可するポリシーに変更する: [`Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy)
- 参考: [PowerShell Execution Policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.4)、[Set-ExecutionPolicy のドキュメント](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/set-executionpolicy)
:::
::::
:::::

## よくあるインストールのトラブル

### インストール権限がない場合

Windows PowerShell を使っている場合、インストール中に Git for Windows のインストール権限が制限されることがあります:

1. [gitbash のリリースページ](https://github.com/git-for-windows/git/releases/) からアーキテクチャに対応するインストールパッケージ (たとえば Git-${version}-64-bit.tar.bz2) をダウンロードして展開します
2. `bin` ディレクトリにある `bash.exe` を実行します
3. 開いたターミナルで `eval "$(curl https://get.x-cmd.com)"` を実行してインストールを完了させます

## x-cmd を使う

### POSIX シェル (Bash、Zsh) で

インストールが完了したら、[クイックスタート](/ja/start/get-started.md) を読んでください ~ このガイドでは、x-cmd の主要機能をすばやく習得できます。

### POSIX 以外のシェル (Fish、Elvish、Nushell、Xonsh) で

インストールが完了したら、対象のシェルを起動するときに x-cmd が自動で読み込まれるように、該当するコマンドを実行します:

```bash
x fish --setup
```

このコマンドは Fish の設定ファイルに x-cmd を読み込むコードを 1 行追加します。

ほかの POSIX 以外のシェルのドキュメント:
- [fish](/ja/start/fish.md)
- [elvish](/ja/start/elvish.md)
- [nushell](/ja/start/nushell.md)
- [xonsh](/ja/start/xonsh.md)
- [tcsh](/ja/start/tcsh.md)

## Windows パッケージマネージャの向上

x-cmd はパッケージマネージャの体験を良くするために、次のモジュールを用意しています:

::::ul
:::li [x scoop](/ja/mod/scoop.md)
scoop コミュニティが支えるオープンソースのツールマネージャー。ソフトの高速検索とプロキシやミラーの設定機能を提供します。
:::
:::li [x choco](/ja/mod/choco.md)
長い実績を持つ Windows 向けのソフトウェアツールマネージャー。
:::
:::li [x winget](/ja/mod/winget.md)
Microsoft が公式に配布しているソフトウェアツールマネージャー。ソフトの高速検索とプロキシやミラーの設定機能を提供します。
:::
::::

## WSL2 での使用体験の向上

### WSL 環境から Windows とやり取りするときの改善

- WSL が検出された場合は、デスクトップアプリの挙動が Windows の GUI アプリを使います。`x open <file|url>`、`x browse <file|url>` は Windows の既定のブラウザを開きます
- [pwsh モジュール](/ja/mod/pwsh.md) は PowerShell を使って、ホスト情報の取得と管理を実現しています

### wslx と wslr コマンド

v0.5.10 から、wsl の使い心地を改善するために `wslx` と `wslr` コマンドと [wsl モジュール](/ja/mod/wsl.md) が用意されています:

```bash
# wsl 環境で x ls を実行する
wslx ls

# wsl 環境で jq を実行する。wslr は wsl のデフォルトユーザースペース配下の binpath を読み込む
wslr jq
```

## FAQ

:::details [ソフトウェアのインストールが制限された環境で x-cmd を入れる](#no-installation-permission) {open}
x-cmd のインストール中に git for windows のインストール制限に当たった場合は、「インストール権限がない場合」の節にある解決策を参照してください。
:::

:::details x-cmd が Busybox-For-Windows をサポートしない理由 {open}
現在 x-cmd は **Busybox-For-Windows** で直接は動作しません:
- `busybox for windows` には一部のシステムファイルの互換機能がありません
- 対応させると内部設計がとても複雑になり、エンジニアリングの品質が落ちてしまいます
- 実際の利用シーンと WSL2 の普及拡大を考えると、この技術方向への開発は当面行いません
:::

:::details Windows における x-cmd の最適化への取り組み {open}
1. Git-Bash のパフォーマンスには難があるものの、利用体験を保つため x-cmd はテーマやその他のモジュールを適応させています
2. WSL2 はほぼ完璧な Linux 体験を提供し、x-cmd もその上で効率よく動作します
3. Windows ユーザー向けに [pwsh](/ja/mod/pwsh.md)、[scoop](/ja/mod/scoop.md)、[winget](/ja/mod/winget.md)、[choco](/ja/mod/choco.md) などのモジュールを用意しています
:::
