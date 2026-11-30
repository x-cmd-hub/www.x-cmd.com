---
url: /ja/mod/endlessh.md
---
# x endlessh

endlessh モジュールは endlessh-go に迅速な起動と管理機能を提供する Docker ベースのラッパーモジュールです。

endlessh-go (https://github.com/shizunge/endlessh-go) は Go で実装されたハニーポットツールです。悪意あるスキャナや自動攻撃スクリプトを保留状態にすることで攻撃者の時間とリソースを消費する、endlessh の強力な機能を継承しています。

endlessh 不同的是、Prometheus メトリクスと Grafana ダッシュボードをエクスポートでき、攻撃元をより直感的に可視化できます（可視化ダッシュボードが必要なユーザーは endlessh-go の Github リポジトリに詳しい手順があります）。

## 使用例

デフォルト設定で endlessh コンテナを作成して実行する

```sh
x endlessh run
```

'test' という名前の endlessh コンテナを作成して起動する

```sh
x endlessh run --name test
```

ssh でポート 2222 で実行中の endlessh コンテナに接続する

```sh
x endlessh test
```

実行中の endlessh コンテナのログを表示する

```sh
x endlessh log
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x endlessh run](/ja/mod/endlessh/run.md) | endlessh コンテナを作成して実行する |
| [x endlessh test](/ja/mod/endlessh/test.md) | ssh で実行中の endlessh コンテナに接続する |
| [x endlessh log](/ja/mod/endlessh/log.md) | 実行中の endlessh コンテナのログを表示する |
| [x endlessh status](/ja/mod/endlessh/status.md) | endlessh コンテナの状態情報を表示する |
| [x endlessh stop](/ja/mod/endlessh/stop.md) | endlessh コンテナを停止する |
| [x endlessh restart](/ja/mod/endlessh/restart.md) | endlessh コンテナを再起動する |
