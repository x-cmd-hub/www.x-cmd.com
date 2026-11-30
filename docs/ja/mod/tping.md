---
url: /ja/mod/tping.md
---
# x tping

このモジュールは TCP プロトコルを利用し、curl を用いてローカルマシンから対象ホストとポートへの単純な平文 TCP 接続を確立します。


::: tip v8.4 より前のバージョンの curl や Windows の curl.exe では、ターゲットホストからデータを取得する際に TCP 接続を手動で切断する必要があるという問題を解決するには、
'x cosmo curl' を使って cosmo の curl バイナリを呼び出してください。

cosmo については 'x cosmo -h' で確認できます
:::


## 使用例

デフォルトモード（詳細モード、ポート80）で ping の結果を出力する

```sh
x tping bing.com
```

ping の結果をヒートマップとして表示する

```sh
x tping --heatmap bing.com
```

ping の結果を棒グラフモードで表示する

```sh
x tping --bar bing.com:80
```

10 回 ping した後に停止する（ping 回数の上限）

```sh
x tping -n 10 bing.com
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x tping run](/ja/mod/tping/run.md) | TCP 接続を送信する |
