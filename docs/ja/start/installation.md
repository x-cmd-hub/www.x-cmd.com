---
url: /ja/start/installation.md
---

# インストールガイド

このガイドでは、さまざまなシェル環境や OS での x-cmd のインストール、更新、アンインストールについて説明します。

x-cmd は POSIX Shell 互換の構文で書かれたコマンドラインライブラリ／ツールボックスで、柔軟性と軽量な動作を最優先に設計されています。システムへの影響を抑えるため、x-cmd コアのランタイムは既にインストールされているシステムコマンドだけに依存し、ユーザーのディレクトリ内だけで動作します。そのため、インストールも日常的な利用のほとんどで root 権限は必要ありません。

システムやシェルによっては違いがあります。ユーザーからのフィードバックとサポートのおかげで、x-cmd はその差異にもソリューションを提供しています。

インストールが正常に完了したら、[スタートガイド](/ja/start/get-started.md) をぜひ読んでください。自動補完、テーマのカスタマイズ、モジュール管理、パッケージ管理など、x-cmd の主要機能を素早く把握できます。

## POSIX Shell のインストールスクリプトを使う

最も手軽なインストール方法は、[get.x-cmd.com](https://github.com/x-cmd/get/blob/main/index.html) で公開されている公式の x-cmd インストールスクリプトを使うことです。

このスクリプトは POSIX Shell 互換の構文で書かれています。`curl` か `wget` でダウンロードし、**bash、zsh、dash、ash** の下で直接実行できます。

::::ul
:::li `curl` コマンドでインストール
```sh
eval "$(curl https://get.x-cmd.com)"
```
:::

:::li `wget` コマンドでインストール
```sh
eval "$(wget -O- https://get.x-cmd.com)"
```
:::
::::

<Terminal
   demo="/start/install-cmd-curl.en.json,/start/install-cmd-wget.en.json"
   btn="curl,wget"
   name="curl,wget"
   desc="curl command installation,wget command installation"
   size="large"
/>

## Fish、Elvish、Nushell、Xonsh、Tcsh へのインストール

インストールスクリプトは POSIX Shell の構文を使うため、POSIX 以外のシェル環境では直接実行できません。次のコマンドを使ってください：

::: code-group

```bash [curl]
curl https://get.x-cmd.com | sh
```

```bash [wget]
wget -O- https://get.x-cmd.com | sh
```

:::

インストール後、シェルの起動時に x-cmd を自動的に読み込むようにするには、`x <shell-name> --setup` コマンドで設定します：

```bash
~/.x-cmd.root/bin/x-cmd fish --setup
```

トピックドキュメント：
- [fish](/ja/start/fish.md)
- [elvish](/ja/start/elvish.md)
- [nushell](/ja/start/nushell.md)
- [xonsh](/ja/start/xonsh.md)
- [tcsh](/ja/start/tcsh.md)

## Windows と PowerShell へのインストール

ダウンロードできるよう [x-cmd.bat](https://get.x-cmd.com/x-cmd.bat) のバッチスクリプトを用意しています。ダブルクリックでインストールを開始します。

あるいは PowerShell から呼び出すこともできます：

```powershell
[System.Text.Encoding]::GetEncoding("utf-8").GetString($(Invoke-WebRequest -Uri "https://get.x-cmd.com/x-cmd.ps1").RawContentStream.ToArray()) | Invoke-Expression
```

- 詳しいドキュメント：[Windows インストール](/ja/start/windows.md)、[PowerShell トピック](/ja/start/powershell.md)

## システムパッケージマネージャー経由でのインストール

### Homebrew (macOS & Linux)

[![Homebrew Version](https://img.shields.io/homebrew/v/x-cmd?logo=homebrew&style=flat&colorA=18181B&colorB=107fbc&label=Homebrew)](https://formulae.brew.sh/formula/x-cmd)

x-cmd は [Homebrew/homebrew-core](https://github.com/Homebrew/homebrew-core) に正式採用されています — Homebrew のメンテナーが macOS と Linux 向けのプリビルドボトルを提供するため、ローカルでのコンパイルは不要です。

::::ol
:::li インストールコマンドを実行する
```sh
brew install x-cmd
```
:::
:::li インストールが正常に完了したら、現在のユーザー環境で有効化する <sup><Link href="/start/system-installation#currently-supported-system-package-managers"><i class="i-carbon:information-filled" /></Link></sup>
```sh
x-cmd
```
:::
::::

### APT (Ubuntu/Debian)

x-cmd は [ITP #1099644](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644) を通じて Debian の公式リポジトリへの収録を申請しています。レビューと助言に時間を割いてくれた [Benj. Mako Hill](https://mako.cc/)（Debian 開発者）に感謝します。

申請はまだ進行中で、現状は次のとおりです：

1. ポリシーに準拠した `.deb` パッケージを作成し、レビューアーがアクセスできる場所に配置する。このステップは完了済みで、アーティファクトは [GitHub Releases](https://github.com/x-cmd/x-cmd/releases) にあります。

2. GPG 署名と `Release` メタデータを持つ公式 APT リポジトリを立ち上げる。[`x-cmd/deb`](https://github.com/x-cmd/deb) の骨格は用意済みで、GPG 署名の追加を進めています。

Debian のパッケージングプロセスに慣れているなら、レビューやテスト、Sponsor の推薦に協力してください — [bug 1099644](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644) に返信するだけです。**x-cmd が主要ディストリビューションに入ることを支援しているすべての開発者に感謝します。**

x-cmd の deb パッケージの利用とパッケージングの詳細は [x-cmd.com/deb](https://x-cmd.com/deb/) を参照してください。

#### 公式 APT リポジトリ（推奨）

x-cmd は公式 APT リポジトリを [`https://www.x-cmd.com/deb/`](https://github.com/x-cmd/deb) で公開しています。パッケージはアーキテクチャ非依存（`Architecture: all`）で、amd64、arm64、armhf、i386 に自動的に対応します：

::::ol
:::li リポジトリを追加する
```sh
echo "deb [trusted=yes] https://www.x-cmd.com/deb/ stable main" \
  | sudo tee /etc/apt/sources.list.d/x-cmd.list
```
:::
:::li 更新してインストールする
```sh
sudo apt update
sudo apt install -y x-cmd
```
:::
::::


#### .deb の直接ダウンロード

リポジトリの追加が面倒なら、GitHub Releases から `.deb` をダウンロードしてください：

```sh
curl -LO https://github.com/x-cmd/x-cmd/releases/latest/download/x-cmd_0.10.10_all.deb
sudo apt install ./x-cmd_0.10.10_all.deb
```

インストールが正常に完了したら有効化します：

```sh
x-cmd
```

### RPM (Fedora)

x-cmd は [Bugzilla #2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807) を通じて Fedora の公式リポジトリへの収録を申請しています。レビューと助言に時間を割いてくれた Artur Frenszek-Iwicki（Fedora パッケージャー）に感謝します。

申請はまだ進行中で、現状は次のとおりです：

1. ポリシーに準拠した `.rpm` パッケージを、レビューを複数回重ねながら作成する。現在提出されているバージョンは v0.10.10 です。

2. 公式収録の前に、現在のビルドは Fedora 公式の [COPR `x-cmd/x-cmd`](https://copr.fedorainfracloud.org/coprs/x-cmd/x-cmd) から入手できます。Fedora 44 / CentOS Stream 10 / Fedora rawhide に対応しています。

Fedora のパッケージングに慣れているなら、レビューや Sponsor の推薦に協力してください — [bug 2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807) に返信してください。**x-cmd が主要ディストリビューションに入ることを支援しているすべての開発者に感謝します。**

x-cmd の RPM パッケージの利用とパッケージングの詳細は [x-cmd.com/rpm](https://x-cmd.com/rpm/) を参照してください。

#### COPR 経由でのインストール（推奨）

COPR は Fedora 公式のサードパーティビルド・配布サービスで、Fedora のインフラが自動的に署名するため、追加の信頼設定は不要です：

::::ol
:::li COPR リポジトリを有効にする
```sh
sudo dnf copr enable x-cmd/x-cmd
```
:::
:::li x-cmd をインストールする
```sh
sudo dnf install x-cmd
```
:::
::::

インストールが正常に完了したら有効化します：

```sh
x-cmd
```


### APK (Alpine)

x-cmd は [MR !104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548) を通じて Alpine の公式リポジトリへの収録を申請しています。レビューと助言に時間を割いてくれた [@qaqland](https://gitlab.alpinelinux.org/qaqland) と [@Sertonix](https://gitlab.alpinelinux.org/Sertonix) に感謝します。

申請はまだ進行中で、現状は次のとおりです：

1. ポリシーに準拠した `APKBUILD` を作成し、CI のビルドチェックを通す。

2. GPG 署名付きの公式 apk リポジトリを立ち上げる。[`x-cmd/apk`](https://github.com/x-cmd/apk) の骨格は用意済みで、署名の追加を進めています。

Alpine のパッケージングに慣れているなら、レビューや Sponsor の推薦に協力してください — [!104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548) に返信してください。**x-cmd が主要ディストリビューションに入ることを支援しているすべての開発者に感謝します。**

#### 公式 apk リポジトリ（推奨）

x-cmd は公式 apk リポジトリを [`https://www.x-cmd.com/apk/`](https://github.com/x-cmd/apk) で公開しています。アーキテクチャ非依存のパッケージは 1 つだけです：

::::ol
:::li リポジトリを追加する
```sh
echo "https://www.x-cmd.com/apk/" | sudo tee -a /etc/apk/repositories
```
:::
:::li 更新してインストールする
```sh
sudo apk update
sudo apk add --allow-untrusted x-cmd
```
:::
::::

:::tip
リポジトリはまだ GPG 署名されていないため、インストールには `--allow-untrusted` が必要です。署名が有効化されれば、このオプションは削除できます。
:::

インストールが正常に完了したら有効化します：

```sh
x-cmd
```

### AUR (ArchLinux)

[![Arch AUR Version](https://img.shields.io/aur/version/x-cmd?logo=archlinux&style=flat&colorA=18181B&colorB=107fbc&label=AUR)](https://aur.archlinux.org/packages/x-cmd)

x-cmd は現在 [AUR](https://aur.archlinux.org/packages/x-cmd) で公開されており、x-cmd チームが直接管理しています。長期的な目標は公式の Arch リポジトリへの収録（`pacman` で直接インストールできる状態）で、それには Sponsor を引き受ける Trusted User または開発者が必要です。

現在の状況：

1. AUR パッケージは活発に保守されており、x-cmd のリリースと同期しています。

2. AUR パッケージを公式リポジトリに登録する準備ができているかどうかの判断の目安は、Arch コミュニティにとって概ね 2 つに集約されます。投票数（通常は 10 票以上で TU/Dev の関心を引く）と、TU/Dev が Sponsor を引き受けるかどうかです。どちらもレビューを書く必要はなく、手軽に実行できます。

x-cmd をインストールしているなら、[AUR ページ](https://aur.archlinux.org/packages/x-cmd) に投票をしてください。Arch の TU や開発者を知っているなら、x-cmd を紹介してください。**x-cmd が主要ディストリビューションに入ることを支援しているすべての開発者に感謝します。**

::::ol
:::li インストールコマンドを実行する
```sh
sudo yay -S x-cmd
# または
sudo paru -S x-cmd
```
:::
:::li インストールが正常に完了したら、現在のユーザー環境で有効化する <sup><Link href="/start/system-installation#currently-supported-system-package-managers"><i class="i-carbon:information-filled" /></Link></sup>
```sh
x-cmd
```
:::
::::


## その他のインストール方法

::::ul
:::li Docker コンテナ
`curl` や `wget` がプリインストールされていない最小構成の Linux コンテナ環境では、次のようにします：

```bash
x docker run -x -it <container name or id>
x docker setup <container name or id>
```

- 参考：[Docker モジュールのドキュメント](/ja/mod/docker.md)
:::

:::li SSH でのリモートインストール
x-cmd のオールインワンインストールパッケージを scp でリモートサーバーのユーザーディレクトリに配置し、展開と自動設定を実行します。

- 参考：[Air-Gap インストール](/ja/start/airgap.md)
:::
::::

## その他のシステムパッケージマネージャー

| パッケージマネージャー | 状況 | 追跡 |
|---------|------|------|
| apt | レビュー中 | [Debian](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1099644), [Kali](https://bugs.kali.org/view.php?id=9101) |
| apk | レビュー中 | [Alpine MR !104548](https://gitlab.alpinelinux.org/alpine/aports/-/merge_requests/104548) |
| pacman | レビュー中 | [Arch AUR ページ](https://aur.archlinux.org/packages/x-cmd) |
| dnf | レビュー中 | [Red Hat Bugzilla #2351807](https://bugzilla.redhat.com/show_bug.cgi?id=2351807) |

## FAQ

### Q: x-cmd を更新するにはどうすればよいですか？

`x upgrade` を実行します：

```bash
x upgrade
```

あるいはインストールスクリプトを再実行します：

```bash
eval "$(curl https://get.x-cmd.com)"
```

アップグレードの過程で古いバージョンの x-cmd が削除されることはなく、開いている他のシェル環境にも影響しません。[アップグレードのドキュメント](/ja/start/upgrade.md) を参照してください。


### Q: x-cmd をアンインストールするにはどうすればよいですか？

次を実行します：

```bash
x uninstall self
```

これにより `~/.x-cmd.root` ディレクトリが削除され、シェル設定ファイル (例えば `~/.bashrc`) から x-cmd の読み込みコマンドが取り除かれます。

アンインストールの前に、実行中のプロセスが x-cmd を呼び出していないことを確認してください。[アンインストールのドキュメント](/ja/start/uninstall.md) を参照してください。
