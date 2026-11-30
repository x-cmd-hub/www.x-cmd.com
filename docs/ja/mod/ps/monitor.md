---
url: /ja/mod/ps/monitor.md
---
# x ps monitor

単一の PID の CPU / メモリ使用量を 1 秒ごとにポーリングし、最後に cpu、rss_kb、threads（Linux では children も）の min/max/avg を含む YAML サマリーを出力します。デフォルトのサンプル数は 5 です。-c 0 を指定すると Ctrl-C かプロセスの終了まで動作し続ける。

## 使用例

例: PID 1234 を監視する（デフォルト 5 サンプル）

```sh
x ps monitor 1234
```

例: 60 サンプル（約 1 分）

```sh
x ps monitor --count 60 1234
```

例: 継続実行し、Ctrl-C で終了する

```sh
x ps monitor --count 0 1234
```

## 使用方法

```sh
x ps monitor <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | 対象プロセス ID |
