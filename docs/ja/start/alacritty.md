---
url: /ja/start/alacritty.md
---

# Alacritty - 高速なクロスプラットフォーム OpenGL ターミナルエミュレータ

**Alacritty** はパフォーマンス重視で設計されたターミナルエミュレータで、**ミニマルな設計、際立った速さ、クロスプラットフォームな互換性** のおかげで開発者に広く支持されています。Rust で書かれ、OpenGL による GPU アクセラレーション付きレンダリングを使っているため、テキストの多い状況でもスクロールはなめらかで、操作の応答性も保たれます。

タブやリモート接続、複数ペインのレイアウトといった複雑な機能を組み込んだ多くのターミナルとは異なり、Alacritty は **一つのことに集中し、それを徹底する** ことに専念しています: **高速で安定、そして美しいターミナル体験** を提供することです。コマンドラインを使いこなしたい人、システム管理者、そしてクリーンで高効率なターミナルツールを求めているプログラマーにとって、Alacritty は理想的な選択です。

![alacritty.bat](/ja/image/start/alacritty.bat.webp)

## インストール

Alacritty は主要なプラットフォームに対応しています。公式のビルド済みパッケージを選ぶことも、必要に応じてソースから自分でビルドすることもできます。

::::ul
:::li Windows
2 つのインストール方法を選べます:

- **[Installer (.msi)](https://github.com/alacritty/alacritty/releases)**: [Alacritty-v0.15.1-installer.msi](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1-installer.msi) — クリックするだけで自動インストールされ、スタートメニューにショートカットが作られます
- **[Portable (.exe)](https://github.com/alacritty/alacritty/releases)**: [Alacritty-v0.15.1-portable.exe](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1-portable.exe) — USB メモリから起動したい場合や、インストールせずに使う環境向けです
:::

:::li Linux
Alacritty はすべてのディストリビューション向けのパッケージを提供しているわけではありませんが、ソースから簡単にビルドできます:

1. 依存関係をインストールする（Ubuntu を例に）:
   ```bash
   sudo apt install cmake pkg-config libfreetype6-dev libfontconfig1-dev libxcb-xfixes0-dev python3
   ```

2. Rust のツールチェーンをインストールする:
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   rustup override set stable
   rustup update stable
   ```

3. ソースを clone してコンパイルする:
   ```bash
   git clone https://github.com/alacritty/alacritty.git
   cd alacritty
   cargo build --release
   ```

コンパイルされたバイナリは `target/release/alacritty` に置かれます。

👉 完全なインストール手順: [Linux インストールガイド](https://github.com/alacritty/alacritty/blob/master/INSTALL.md)
:::

:::li macOS
公式の `.dmg` パッケージを用意しています: [Alacritty-v0.15.1.dmg](https://github.com/alacritty/alacritty/releases/download/v0.15.1/Alacritty-v0.15.1.dmg)

ダウンロード後はダブルクリックして開き、**Alacritty** をアプリケーションフォルダにドラッグすればインストールが完了します。

Homebrew 経由でもインストールできます:
```bash
brew install --cask alacritty
```
:::
::::

## 設定

Alacritty の設定ファイルは TOML 形式です。内容がはっきりしていて読みやすく、編集もかんたんにできます。設定ファイルから、フォントのスタイル、配色、キー割り当て、カーソル形状、ウィンドウの挙動など細かい点を自由に調整できます。

::::ul
:::li 設定ファイルの位置
- Linux/macOS: `~/.config/alacritty/alacritty.toml`
- Windows: `%APPDATA%\alacritty\alacritty.toml`

初回起動時に設定ファイルが見つからない場合は、Alacritty は内蔵のデフォルト値を使います。
:::

:::li フォント設定の例
Alacritty で `FiraCode Nerd Font` をサイズ 14 で使うように設定します:

```toml
[font]
normal.family = "FiraCode Nerd Font"
size = 14.0
```

より詳しい設定ドキュメントは [公式 Config Manual](https://alacritty.org/config-alacritty.html) を参照してください。
:::

:::li X-CMD との併用
フォントを設定したあとは、`x-cmd` の `theme` モジュールを使って、テーマのスタイルをコマンド一つで切り替えられます:

```bash
x theme --app
```

![alacritty.theme.1](/ja/image/start/alacritty.theme.1.webp)

`x-cmd` に組み込まれたサードパーティの装飾ツール、[Oh My Posh](/ja/mod/ohmyposh.md) や [Starship](/ja/mod/starship.md) を使うこともできます:

![alacritty.theme.2](/ja/image/start/alacritty.theme.2.webp)
:::
::::

## プロジェクト情報

- GitHub リポジトリ: [github.com/alacritty/alacritty](https://github.com/alacritty/alacritty)
- 配色を収めたリポジトリ: [alacritty/alacritty-theme](https://github.com/alacritty/alacritty-theme)
