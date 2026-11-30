---
url: /ja/mod/worker/stop.md
---
# x worker stop

指定したワーカープロセスを停止し、状態ファイルを削除する


::: tip
プロセスが終了しない場合、--timeout を増やしてください（既定は 3 秒）。タイムアウト後は SIGKILL が送信されます。ログと cmd ファイルは保持されます
:::


## 使用方法

```sh
x worker stop [OPTIONS]
```

## オプション

| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `--ns` |  | 名前空間を指定する |
| `--name` |  | ワーカー名を指定する |
| `--timeout` |  | SIGKILL を強制する前に SIGTERM を待つ秒数 |
