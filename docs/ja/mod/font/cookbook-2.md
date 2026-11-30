---
url: /ja/mod/font/cookbook-2.md
---

# フォントのインストール後の重要なステップ: ターミナルエミュレータとエディタを設定する

**重要なお知らせ:** システムにフォントをインストールしただけでは（たとえば `x font install` コマンドを使った場合）、ターミナルエミュレータやコードエディタがそれを使うとは限りません！ 新しくインストールしたフォントを使うように、アプリケーションを手動で設定する必要があります。特殊な記号を含む Nerd Font のようなフォントでは、これが特に重要です。

よく使われるターミナルエミュレータとコードエディタの設定方法をいくつか紹介します:

## VS Code 統合ターミナル

1.  左下の「設定」に移動します。
2.  検索バーに `terminal.integrated.fontFamily` と入力します。
3.  値をインストールした Nerd Font の名前に設定します。たとえば `"FriaCode Nerd Font"` です。
4.  次に `terminal.integrated.fontLigatures` を検索し、そのオプションをオンにしてフォントのリガチャーを有効にします（フォントが対応している場合）。

または、JSON の設定項目を追加します

```json{2}
{
  "terminal.integrated.fontFamily": "FiraCode Nerd Font"
}
```

## Windows Terminal (Windows)

1.  ショートカット <kbd>Ctrl</kbd> + <kbd>,</kbd> でターミナルの設定を開きます。
2.  「デフォルト」を選択 --> 「外観」をクリック --> 「フォント」の項目で使いたいフォントを選ぶ --> 「保存」をクリックします。
    ![terminal_font.win](/ja/image/start/terminal_font.win.1.webp)
3.  あるいは左側のナビゲーションバーで、設定したい `Profile` を選びます（`PowerShell`、`CMD`、`WSL` など）。
4.  さらに、`Settings` 画面の左下の「Open JSON File」ボタンから `settings.json` を開いて編集することもできます:
    ```json{4-6}
    {
      "profiles": {
        "defaults": {
          "font": {
              "face": "FiraCode Nerd Font Mono"
          }
        }
      }
    }
    ```

## iTerm2 (macOS)

1.  ショートカット <kbd>⌘</kbd> + <kbd>,</kbd> でターミナルの設定を開きます。
2.  `Profiles` -> `Text` に移動します。
3.  `Font` の項目でフォントを探して選びます。
4.  リストからインストールした Nerd Font を選びます。たとえば `Fira Code Nerd Font` です。
5.  フォントがリガチャーに対応している場合（たとえば Fira Code）、`Use ligatures` をチェックして有効にします。

![iTerm2-SetupFont](/ja/image/mod/font.2_1.webp)

## Terminal.app (macOS)

1.  ショートカット <kbd>⌘</kbd> + <kbd>,</kbd> でターミナルの設定を開きます。
2.  「プロフィール」を選択 --> フォントの「変更...」をクリック --> 「フォント」の項目で使いたいフォントを選びます。
    ![Terminal.app-SetupFont](/ja/image/start/terminal_font.darwin.1.webp)

## Warp (クロスプラットフォーム)

1. 右上のアバターをクリック -> 「設定」を選択します。
2. 「font」設定を検索 -> 該当するフォントを選びます。

![Warp-SetupFont](/ja/image/mod/font.2_2.webp)

## Alacritty (クロスプラットフォーム)

1.  `alacritty.yml` の設定ファイルを編集します（通常は `~/.config/alacritty/alacritty.yml` にあります）。
2.  `font` の項目を見つけ、`normal`、`bold`、`italic` の `family` をインストールした Nerd Font の名前に変更します。
    ```yaml
    font:
      normal:
        family: FriaCode Nerd Font # インストールしたフォント名に置き換える
        style: Regular
      bold:
        family: FriaCode Nerd Font
        style: Bold
      italic:
        family: FriaCode Nerd Font
        style: Italic
      size: 14.0 # フォントサイズ、必要に応じて調整できます
    ```

## Kitty (クロスプラットフォーム)

1.  `kitty.conf` の設定ファイルを編集します（通常は `~/.config/kitty/kitty.conf` にあります）。
2.  次の行を追加するか、変更します:

    ```properties
    font_family         FriaCode Nerd Font # インストールしたフォント名に置き換える
    bold_font           auto
    italic_font         auto
    font_size           14.0 # フォントサイズ、必要に応じて調整できます
    disable_ligatures   never # リガチャーを有効にする
    ```

## Ghostty (クロスプラットフォーム)

`config` の設定ファイルを編集します（通常は `~/.config/ghostty/config` にあります）

```properties{1}
font-family = FriaCode Nerd Font
font-style = Medium
font-size = 18
```

## GNOME Terminal (Linux)

1.  `GNOME Terminal` を開く -> 右クリックするかナビゲーションから選ぶ -> `Preferences`。
2.  設定したい `Profile` を選びます。
3.  `Text` タブで `Custom font` をチェックします。
4.  フォント選択ボタンをクリックし、インストールした Nerd Font を選びます。

## Konsole (Linux)

1. ナビゲーションバーの「設定」を選択して設定を開きます。
2. `Profiles` で、対象の `Profile` の「新規」または「編集」をクリックします。
3. 設定を入力したら「外観」を選択 -> フォントの「選択...」をクリックし、インストールした Nerd Font を選びます。

## Termux (Android)

1. 対象のフォントファイルの名前を変更して `~/.termux/font.ttf` に移動します。
2. `termux-reload-settings` コマンドを実行して変更を反映します。

:::tip
`font` モジュールでフォントのダウンロードを済ませておくと、Termux 環境かどうかを検出して、1 つのフォントを選ぶ対話モードに入ります。選択のあと <kbd>Enter</kbd> を押すと、上記の操作が自動的に実行され、フォントが有効になります。

```sh
x font
```
:::

## フォントが有効になっているかの確認

設定が完了したら、ターミナルエミュレータやコードエディタを必ず**再起動**してください。そのあと、次の方法でフォントが正しく表示されるか確認できます:

*   **Powerline/Oh My Posh/Starship の記号を表示する:** これらのツールを使っている場合は、プロンプトに正しい矢印、ブランチ、ロックなどの特殊な記号が現れるか見てみましょう。Nerd Font のアイコン文字セットが有効かどうかを確認する最も直接的な方法です。
*   **ファイルタイプのアイコンを表示する:** `x yazi` や `x eza -l --icons` コマンドを使ってみます。ファイルマネージャーやテーマ（`lsd` や Nerd Font を組み合わせた `eza` など）が対応していれば、ファイルやフォルダのアイコンが表示されます。
*   **絵文字を表示する:** ターミナルで絵文字をいくつか入力して（たとえば `😀🚀✨`）、カラーで正しく表示されるか確認します。
*   **コードのリガチャー:** リガチャーに対応したフォント（Fira Code など）をインストールしている場合は、ターミナルや VS Code で `->`、`=>`、`!=`、`===` などを入力して、より美しい 1 つの記号に結合されるか見てみましょう。

すべての確認手順が成功したら、おめでとうございます！ 新しいフォントはターミナルとエディタで正常に有効になっています！
