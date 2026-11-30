---
url: /ja/mod/sleep.md
---
# x sleep

指定した時間だけ実行を一時停止するか、定期的なタスクをスケジュールします。

1s、1m、1h、1d のような人間に読みやすい時間形式に対応しています。

また、タイムスタンプを定期的に出力する beacon と、コマンドをスケジュール実行する schd も提供します。


::: tip 時間形式: s（秒）、m（分）、h（時間）、d（日）
例: 30s、5m、2h、1d
:::


## 使用例

例: 5 秒間停止する

```sh
x sleep 5s
```

例: 30 秒間停止する

```sh
x sleep 30s
```

例: 1 分間停止する

```sh
x sleep 1m
```

例: 1 分間停止してからコマンドを実行する

```sh
x sleep 1m echo "Hello"
```

例: 5 分間停止する

```sh
x sleep 5m
```

例: 1 時間停止する

```sh
x sleep 1h
```

例: 2 時間停止する

```sh
x sleep 2h
```

例: 1 日間停止する

```sh
x sleep 1d
```

例: 複合時間で停止する（1 時間 30 分）

```sh
x sleep 1h 30m
```

例: 5 秒ごとにタイムスタンプを出力する（無限ループ）

```sh
x sleep beacon
```

例: 1 秒ごとにタイムスタンプを出力する

```sh
x sleep beacon 1s
```

例: 10 秒ごとにタイムスタンプを出力する

```sh
x sleep beacon 10s
```

例: 1 分ごとにタイムスタンプを出力する

```sh
x sleep beacon 1m
```

例: 5 秒ごとにコマンドを実行する（無限）

```sh
x sleep schd -i 5s echo "tick"
```

例: 5 秒ごとにコマンドを 10 回実行する

```sh
x sleep schd -i 5s -n 10 echo "tick"
```

例: 1 分ごとに ls を実行する（無限）

```sh
x sleep schd -i 1m -- ls -la
```

例: 10 秒ごとにテストを 5 回実行する

```sh
x sleep schd -i 10s -n 5 -- make test
```

例: 1 時間ごとにバックアップスクリプトを実行する

```sh
x sleep schd -i 1h -- backup.sh
```

例: 停止してから別のコマンドを続けて実行する

```sh
x sleep 5s && echo "Done"
```

例:カウンタ付きループで使用する

```sh
for i in 1 2 3; do x sleep 1s; echo $i; done
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x sleep beacon](/ja/mod/sleep/beacon.md) | タイムスタンプを定期的に出力します（無限ループ、Ctrl-C で停止） |
| [x sleep schd](/ja/mod/sleep/schd.md) | 指定した間隔でコマンドの実行をスケジュールします |
