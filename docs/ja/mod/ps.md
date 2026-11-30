---
url: /ja/mod/ps.md
---
# x ps

実行中のプロセスの情報を表示するための PS プロセスステータスビューアー。

対話式表示、複数出力形式（CSV、JSON、TSV）などをサポートします。

## 使用例

例: 対話型 csv アプリでプロセスを表示する

```sh
x ps
```

例: fzf を使ってプロセスを対話的に表示する

```sh
x ps fz
```

例: 現在のプロセスの起動時刻を取得する

```sh
x ps stime
```

例: PID 1234 の起動時刻を取得する

```sh
x ps stime 1234
```

例: CSV 形式で出力する

```sh
x ps --csv
```

例: ps データを JSON 形式に変換する

```sh
ps -ef | x ps --tojson
```

例: プロセス情報を JSON 形式で出力する

```sh
x ps --json
```

例: ps aux の出力を CSV に変換する

```sh
ps aux | x ps --tocsv
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x ps fz](/ja/mod/ps/fz.md) | fzf を使ってプロセスを対話的に表示する |
| [x ps stime](/ja/mod/ps/stime.md) | プロセスの起動時刻をタイムスタンプで取得する |
| [x ps tree](/ja/mod/ps/tree.md) | BFS 走査を使ってプロセツリーを表示する。

複数の出力形式に対応し、stdout に基づいて自動判別できる。 |
| [x ps monitor](/ja/mod/ps/monitor.md) | 単一の PID の CPU / メモリ使用量を 1 秒ごとにポーリングし、最後に cpu、rss_kb、threads（Linux では children も）の min/max/avg を含む YAML サマリーを出力します。デフォルトのサンプル数は 5 です。-c 0 を指定すると Ctrl-C かプロセスの終了まで動作し続ける。 |
| [x ps --tocsv](/ja/mod/ps/--tocsv.md) | ps データを CSV 形式に変換する |
| [x ps --tojson](/ja/mod/ps/--tojson.md) | ps データを JSON 形式に変換する |
