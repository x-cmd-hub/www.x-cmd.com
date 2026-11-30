---
url: /ja/mod/brew/cookbook-2.md
---

<Terminal demo="/cookbook/mod/brew.2.en.json" size="large" />

# x brew (2) - Homebrew のダウンロード統計とプライバシー設定

## Homebrew 公式のソフトウェアダウンロード統計を得る

`x brew` は Homebrew のコアパッケージと Cask ソフトウェアのダウンロード数・インストール数のデータを表示できます。

```sh
x brew analytics data
```

![x brew analytics data](/ja/image/mod/brew.2_1.webp)

出力形式と参照する日数を指定することもできます。たとえば直近 30 日間に最もダウンロードされた Homebrew の Cask ソフトウェア上位 10 件を CSV 形式で出力するには:

```sh
x brew analytics data cask --csv --30 | head -n 10
```

## Homebrew のトラッキング解析を無効にする

Homebrew は既定で、ソフトウェアのインストール・アンインストール・更新といった操作の使用データを収集し、ソフトウェアのインストールと利用体験を改善しています。

それが気になる場合は、次のコマンドで無効にできます:

```sh
x brew analytics off
```


---
[もっと見る] brew モジュールについて詳しくは x-cmd の公式サイトをご覧ください – x-cmd.com/mod/brew
