---
url: /ja/start/font.md
---

# プラットフォーム別のフォントのインストール

現代のターミナルツールや UI を装飾するソリューションの多くは、アイコン・記号・装飾文字を正しく表示するために追加のフォントパッケージを必要とします。よくある用途は次のとおりです:

- **ファイル一覧の表示をわかりやすくする**: `lsd` のようなツールは、ファイル種別のアイコンで可読性を上げます
- **ターミナルのプロンプトを装飾する**: [starship](/ja/mod/starship.md)、[ohmyposh](/ja/mod/ohmyposh.md)、[x theme](/ja/mod/theme.md) のようなツールは、Git の状態や小さなアイコン、その他の装飾情報を表示するためにフォントに依存しています

これらのツールは通常、[Nerd Fonts](https://www.nerdfonts.com/) プロジェクトのパッチ版フォントを使います。Nerd Fonts には、有名なフォント（FiraCode、Hack、JetBrains Mono など）のパッチ版が含まれており、Powerline 記号と何千ものアイコンが統合されています。

::::ol
:::li フォントをダウンロードしてインストールする
`x font` モジュールでフォントを探してダウンロードします:

```bash
# fzf の対話的 TUI を有効にして、フォントを選んでダウンロードする
x font i

# 特定のフォントを直接ダウンロードする
x font install nerd/FiraCode
```

> `x font` モジュールの詳しい内容は[専用ドキュメント](/ja/mod/font/cookbook-1.md)を参照してください。
:::

:::li ターミナルのフォントを設定する
フォントをシステムにインストールしたら、ターミナルエミュレータがそれを使うように手動で設定する必要があります。

**Windows Terminal**
1. ターミナルの設定を開く --> "既定値" を選択 --> "外観" をクリック --> フォント欄で使いたいフォントを選ぶ --> "保存" をクリック
   ![terminal_font.win](/ja/image/start/terminal_font.win.1.webp)
2. あるいはターミナルの `settings.json` を開いて `font.face` に使いたいフォント名を設定します:
   ```json
   "profiles": {
      "defaults": {
         "font": {
            "face": "FiraCode Nerd Font Mono"
         }
      }
   }
   ```

設定後は、フォントが反映されるようにターミナルを再起動してください。

**macOS Terminal**
1. ターミナルの設定を開く --> "プロファイル" を選択 --> フォントの "変更" をクリック --> フォント欄で使いたいフォントを選ぶ
   ![terminal_font.darwin](/ja/image/start/terminal_font.darwin.1.webp)

設定後は、フォントが反映されるようにターミナルを再起動してください。

アイコンがまだ正しく表示されない場合は、ターミナルでフォント名が正しく設定されているか確認するか、別の Nerd Font の派生版を試してみてください。
:::
::::

## FAQ

:::details 他のターミナルエミュレータやコードエディタでフォントを設定するには？ {open}

より多くのターミナルエミュレータやコードエディタの設定方法は[専用ドキュメント](/ja/mod/font/cookbook-2.md)を参照してください。
:::
