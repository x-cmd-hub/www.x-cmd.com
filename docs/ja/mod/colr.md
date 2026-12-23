---
url: /ja/mod/colr.md
---
# x colr

カラーファインダーは、ANSI カラーと対応するカラーコードを調べるためのツールです。256 色と RGB の両方のカラシステムに対応しています。

## 使用例

256色パレットのすべての色のコードと対応する近似色を一覧表示します

```sh
x colr
```

8色を色コードで示すチャート

```sh
x colr 8
```

green に似た色を探します

```sh
x colr ls green
```

red の近似色を表示します

```sh
x colr --red
```

rgb(0,128,0) に似た色を探します

```sh
x colr 0,128,0
```

#008000 に似た色を探します

```sh
x colr #008000
```

最小 RGB 値 100、最大 RGB 値 200、色域の間隔 50 で虹色を出力します

```sh
x cowsay hello  | x colr rainbow --min 100 --max 200 --step 50
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x colr 8](/ja/mod/colr/8.md) | 8色を色コードで示すチャート |
| [x colr 256](/ja/mod/colr/256.md) | 256色を色コードで示す表 |
| [x colr fz](/ja/mod/colr/fz.md) | 256色パレットのすべての色のコードと対応する近似色を一覧表示します |
| [x colr ls](/ja/mod/colr/ls.md) | 指定した8色または256色の色に似た色を探します |
| [x colr rgb](/ja/mod/colr/rgb.md) | 指定した RGB 色に似た色を探します |
| [x colr rainbow](/ja/mod/colr/rainbow.md) | 虹色で表示した出力内容 |
