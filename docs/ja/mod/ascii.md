---
url: /ja/mod/ascii.md
---
# x ascii

ascii モジュールは、ASCII コード表の照会、文字・画像・芸術的な花火の ASCII アート表示など、ASCII に関するタスクを扱うためのモジュールです。

table サブコマンドを shell/awk で実装している以外に残りのコマンドは pkg または npm を使い、必要に応じてダウンロードして実行します。例えば cfont や map は npm 上でホストされたモジュールを使い、deno を通じて最小権限で必要に応じてダウンロード・実行します。

## 使用例

例: ASCII コード表を表示する

```sh
x ascii table
```

例: 小文字の ASCII コードを表示する

```sh
x ascii table lower
```

例: Ctrl-A の ASCII コードを表示する

```sh
x ascii table ^A
```

例: 16進数 0x41 に対応する文字を表示する

```sh
x ascii table 0x41
```

例: 'x-cmd' を ASCII アートに変換する

```sh
x ascii cfont x-cmd
```

例: 赤から青へのグラデーション付き ASCII アートを作成する

```sh
x ascii cfont x-cmd -g red,blue
```

例: 赤い背景でテキストを中央揃えにする

```sh
x ascii cfont x-cmd -a center -b red
```

例: ASCII 花火アニメーション demo 1 を表示する

```sh
x ascii firework -d 1
```

例: 1-10 の ASCII 折れ線グラフを描く

```sh
seq 1 10 | x ascii graph
```

例: ターミナルに ASCII 世界マップを表示する

```sh
x ascii map
```

例: 画像を ASCII アートに変換する

```sh
x ascii imagec photo.jpg
```

例: ターミナルで Mermaid 図を描画する

```sh
x ascii mermaid
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x ascii table](/ja/mod/ascii/table.md) | ASCII コード表を照会する |
| [x ascii cfonts](/ja/mod/ascii/cfonts.md) | 文字列を ASCII アートに変換する |
| [x ascii imagec](/ja/mod/ascii/imagec.md) | ascii-image-converter を使って画像を ASCII アートに変換する |
| [x ascii map](/ja/mod/ascii/map.md) | 世界地図を見る |
| [x ascii graph](/ja/mod/ascii/graph.md) | ASCII 折れ線グラフを描く |
| [x ascii mermaid](/ja/mod/ascii/mermaid.md) | ターミナル内で Mermaid グラフを描画する |
| [x ascii firework](/ja/mod/ascii/firework.md) | firework-rs をダウンロードして実行し、ASCII アートの花火をシミュレートします（esc キーを押してプログラムを終了） |
