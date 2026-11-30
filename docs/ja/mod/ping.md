---
url: /ja/mod/ping.md
---
# x ping

ホストに到達可能かどうかをテストする ping ネットワーク接続性テストツール。

ヒートマップ、棒グラフなど複数の視覚化出力モードに対応しています。

## 使用例

例: デフォルトで ping bing.com を実行する

```sh
x ping
```

例: ping bing.com

```sh
x ping bing.com
```

例: 8.8.8.8 に 4 個のパケットを送信する

```sh
x ping -c 4 8.8.8.8
```

例: ping の結果をヒートマップで表示する

```sh
x ping --heatmap 8.8.8.8
```

例: ping の結果を棒グラフで表示する

```sh
x ping --bar bing.com
```

例: ping の出力を処理してヒートマップとして表示する

```sh
ping bing.com | x ping vis --heatmap
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x ping --run](/ja/mod/ping/--run.md) | ping コマンドを実行し、結果をグラフ表示する |
| [x ping vis](/ja/mod/ping/vis.md) | 入力された ping コマンドの結果を可視化する |
| [x ping --](/ja/mod/ping/--.md) | ping コマンドを直接実行する |
