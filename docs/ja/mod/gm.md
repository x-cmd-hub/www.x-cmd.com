---
url: /ja/mod/gm.md
---
# x gm

GraphicsMagick は ImageMagick に似た強力な画像処理ツールです。

このモジュールは、主に graphicsmagick が無い環境で pixi を使って graphicsmagick を素早くインストールして利用できるようにするために作られています。

pixi については https://prefix.dev/ を参照するか、'x pixi --help' を実行してください。

## 使用例

jpg 形式の画像を png 形式に変換する

```sh
x gm convert test.jpg test.png
```

新しい幅で画像のサイズを変更する

```sh
x gm convert -resize 300 test.jpg resize-test.jpg
```

convert が対応している画像形式を表示する

```sh
x gm convert -list formats
```

`gm -help` コマンドと同等

```sh
x gm -- -help
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x gm --](/ja/mod/gm/--.md) | 'gm' コマンドを直接実行する |
