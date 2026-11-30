---
url: /ja/mod/font/cookbook-3.md
---

# システムのパッケージマネージャでフォントを入れる

x-cmd のインストールが扱いにくい場面もあります。その場合でも、対象ホストの標準のパッケージマネージャでフォントをインストールできます。

## brew -- macOS、Linux (Linuxbrew 経由) に対応

Brew のフォントパッケージは通常 `font-` で始まっていて、たいてい `homebrew/cask-fonts` という Cask リポジトリにあります。

**フォントを探す**

利用できるすべてのフォントパッケージを探すには、次のようにします:

```bash
brew search font-
```

あるいは、フォント名の一部 (たとえば `fira-code`) が分かっている場合は:

```bash
brew search font-fira-code
```

**フォントをインストールする**

Fira Code Nerd Font をインストールするには:

```bash
brew install font-fira-code-nerd-font
```

Noto Sans CJK をインストールするには:

```bash
brew install font-noto-sans-cjk
```

Hack Nerd Font をインストールするには:

```bash
brew install font-hack-nerd-font
```

## apt -- Debian、Ubuntu、Kali などのディストリビューションに対応

`apt` は Debian とその派生ディストリビューション (Ubuntu、Kali Linux、Mint など) のパッケージマネージャです。フォントパッケージは通常 `fonts-` で始まります。

**パッケージリストを更新する**

検索やインストールの前に、ローカルのパッケージリストを更新しておくとよいです:

```bash
sudo apt update
```

**フォントを探す**

フォントを探すには `apt search` コマンドを使います。たとえば、すべてのフォントパッケージを探すときは:

```bash
apt search fonts-
```

`fira` や `noto` のような特定のフォントを探すときは:

```bash
apt search fonts-fira
apt search fonts-noto
```

**フォントをインストールする**

Fira Code フォントをインストールするには:

```bash
sudo apt install fonts-firacode
```

Noto CJK フォント (中国語・日本語・韓国語の文字を含みます) をインストールするには:

```bash
sudo apt install fonts-noto-cjk
```

Powerline フォント (ターミナルのカスタマイズによく使われます) をインストールするには:

```bash
sudo apt install fonts-powerline
```

**Nerd Fonts に関する注意点**

公式の Debian/Ubuntu リポジトリには、最新すべての Nerd Fonts が直接用意されているとは限りません。次のような対処が必要になることがよくあります:
1.  `fonts-hack-ttf` や `fonts-fira-code` などのベースフォントを入れ、パッチ済みの Nerd Font を自分でダウンロードする。
2.  `ppa:rael-gc/ubuntu-fonts` のようなサードパーティの PPA (Personal Package Archive) を追加する (安全性は自分で確認してください)。
3.  Nerd Fonts の GitHub リポジトリから直接ダウンロードして手動でインストールする (いちばん柔軟なのでおすすめ)。

## apk -- Alpine Linux に対応

`apk` は Alpine Linux のパッケージマネージャで、軽さと安全性で知られています。

**パッケージリストを更新する**

検索やインストールの前に、ローカルのパッケージリストを更新しておくとよいです:

```bash
sudo apk update
```

**フォントを探す**

フォントを探すには `apk search` コマンドを使います。例:

```bash
apk search font-
```

`noto` のような特定のフォントを探すときは:

```bash
apk search font-noto
```

**フォントをインストールする**

Noto フォントをインストールするには:

```bash
sudo apk add font-noto
```

Fira Code フォントをインストールするには (入手できる場合):

```bash
sudo apk add font-fira-code
```

**Nerd Fonts に関する注意点**

Alpine Linux の公式リポジトリに直接用意されている Nerd Fonts は少なめです。通常は次のような対処が必要です:

1.  Nerd Fonts を自分でダウンロードし、`/usr/share/fonts/TTF/` や `/usr/local/share/fonts/` などのディレクトリに配置する。
2.  `fc-cache -fv` を実行してフォントキャッシュを更新する。

## pacman -- Arch Linux、Manjaro、EndeavourOS などのディストリビューションに対応

`pacman` は Arch Linux とその派生ディストリビューション (Manjaro など) のパッケージマネージャです。

**パッケージリストを更新する**

検索やインストールの前に、ローカルのパッケージデータベースを同期しておくとよいです:

```bash
sudo pacman -Sy
```

**フォントを探す**

フォントを探すには `pacman -Ss` コマンドを使います。例:

```bash
pacman -Ss font
```

Nerd Fonts を探すには:

```bash
pacman -Ss nerd-font
```

**フォントをインストールする**

Fira Code フォントをインストールするには:

```bash
sudo pacman -S ttf-fira-code
```

Noto CJK フォントをインストールするには:

```bash
sudo pacman -S noto-fonts-cjk
```

よく使う Nerd Fonts (Hack Nerd Font など) をインストールするには:

```bash
sudo pacman -S ttf-hack-nerd
```

Nerd Fonts Symbols をインストールするには (別の記号用フォントが必要な場合):

```bash
sudo pacman -S ttf-nerd-fonts-symbols
```

**AUR (Arch User Repository) に関する注意点**

最新やマイナーな Nerd Fonts は公式リポジトリに無いことが多く、AUR (Arch User Repository) で見つかります。AUR パッケージのインストールには通常 AUR ヘルパー (`yay` や `paru` など) が必要です。

たとえば `yay` で Fira Code Nerd Font をインストールするには:

```bash
yay -S ttf-fira-code-nerd
```

## scoop -- Windows に対応

`scoop` は macOS の Homebrew に似た Windows 用のコマンドラインインストーラです。ソフトウェアパッケージは "bucket" によって整理されています。

**Scoop のインストール (未インストールの場合)**

PowerShell で次を実行します:

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser # 実行は一度だけで十分です
irm get.scoop.sh | iex
```

**フォントの bucket を追加する**

Scoop のフォントは通常 `nerd-fonts` や `extras` などの bucket にあります。まずこれらの bucket を追加する必要があります:

```powershell
scoop bucket add nerd-fonts
scoop bucket add extras
```

**フォントを探す**

フォントを探すには `scoop search` コマンドを使います。例:

```powershell
scoop search font
```

Nerd Fonts を探すには:

```powershell
scoop search nerd-font
```

**フォントをインストールする**

Fira Code Nerd Font をインストールするには:

```powershell
scoop install fira-code-nerd-font
```

Hack Nerd Font をインストールするには:

```powershell
scoop install hack-nerd-font
```

Noto Fonts をインストールするには (`extras` bucket にある場合があります):

```powershell
scoop install noto-fonts
```

**ヒント**

*   `scoop` でインストールしたフォントは通常、Windows のフォントディレクトリに自動的に登録されます。
*   インストール後、新しいフォントが反映されるには、ターミナルやアプリケーションを再起動する必要があるかもしれません。
*   `scoop` は Windows でフォントを管理するごく便利な手段です。とくに Nerd Fonts には向いています。
