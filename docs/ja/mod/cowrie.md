---
url: /ja/mod/cowrie.md
---
# x cowrie

Docker を基盤とした cowrie モジュールは、cowrie の起動と管理を簡潔に提供し、ユーザーが独自のハニーポット環境を構築してテストしやすくします。

Cowrie (https://github.com/cowrie/cowrie) はオープンソースのインタラクティブなハニーポットプロジェクトです。実際の SSH および Telnet サービス環境をシミュレートし、攻撃者がハニーポット内で自由に活動できるようにしながら、そのすべての行動を記録して、後から攻撃パターンの分析やマルウェアの収集に残します。

## 使用例

デフォルトの設定で cowrie コンテナを作成して実行する

```sh
x cowrie run
```

'test' という名前の Cowrie コンテナを作成して起動する

```sh
x cowrie run --name test
```

ssh を使用して 2223 番ポートで実行されている cowrie コンテナに接続する

```sh
x cowrie test
```

cowrie コンテナの実行ログを表示する

```sh
x cowrie log
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x cowrie run](/ja/mod/cowrie/run.md) | cowrie コンテナを作成して実行する |
| [x cowrie test](/ja/mod/cowrie/test.md) | ssh を使用して実行中の Cowrie コンテナに接続する |
| [x cowrie log](/ja/mod/cowrie/log.md) | cowrie コンテナのログを表示する |
| [x cowrie status](/ja/mod/cowrie/status.md) | cowrie コンテナのステータスを表示する |
| [x cowrie stop](/ja/mod/cowrie/stop.md) | cowrie コンテナを停止する |
| [x cowrie restart](/ja/mod/cowrie/restart.md) | cowrie コンテナを再起動する |
