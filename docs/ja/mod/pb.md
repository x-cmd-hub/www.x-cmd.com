---
url: /ja/mod/pb.md
---
# x pb

コマンドライン用の汎用クリップボードユーティリティです。macOS (pbcopy/pbpaste)、

Windows (clip/powershell)、Linux (xclip/xsel/wl-copy)、Termux に対応しています。

プラットフォームを自動検出し、SSH セッションでは OSC52 を使用します。


::: tip
対応: macOS(pbcopy), Windows(clip/PowerShell), Linux(xclip/xsel/wl-copy), Termux, SSH(OSC52)
:::


## 使用例

パイプされた内容をクリップボードにコピーします（デフォルトは copy）

```sh
echo "hello" | x pb
```

引数のテキストをクリップボードにコピーします

```sh
x pb c hello world
```

クリップボードの内容を貼り付けます

```sh
x pb p
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x pb c](/ja/mod/pb/c.md) | コマンドラインの出力をクリップボードにコピーする |
| [x pb p](/ja/mod/pb/p.md) | クリップボードの内容をコマンドラインに貼り付ける |
