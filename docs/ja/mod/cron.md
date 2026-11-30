---
url: /ja/mod/cron.md
---
# x cron

add、remove、list、マッチングテストに対応した軽量な cron ジョブスケジューラ。

ジョブは名前空間で分離され、名前空間ごとのタイムゾーンに対応しています。

標準の cron 時間形式（分 時 日 月 曜）をサポート。

各ジョブは cron パターン、cmd スクリプト、任意の説明を含むディレクトリとして保存されます。


::: tip 三者の役割分担：cron は繰り返し実行のスケジュールタスク（cron mission、複数のジョブを含む）、bgjob は一度限りのバックグラウンドタスク、worker は常駐バックグラウンドプロセス（デーモンなど）。
詳しい比較は x bgjob --help を参照。
:::


## 使用例

例: 5分ごとに実行され、説明付きのジョブを追加する

```sh
x cron add --name myjob --desc "say hello" "*/5 * * * *" "echo hello"
```

例: 一度だけ実行されるジョブを追加する

```sh
x cron add --once --name greeting "0 9 * * *" "echo good morning"
```

例: すべてのジョブを一覧表示する

```sh
x cron ls
```

例: ジョブを削除する

```sh
x cron rm myjob
```

例: 現在時刻が cron 式に一致するかテストする

```sh
x cron match "*/5 * * * *"
```

例: 指定した時刻が cron 式に一致するかテストする

```sh
x cron match "*/5 * * * *" "30 8 16 4 4"
```

例: 現在の名前空間のスケジュールタイムゾーンを設定する

```sh
x cron tz Asia/Shanghai
```

例: cron デーモンを起動する

```sh
x cron service start
```

例: 名前空間のデーモンをフォアグラウンドでデバッグする

```sh
x cron run --ns mynamespace
```

例: 一度限りのジョブを手動で実行する

```sh
x cron runonce
```

例: 指定したジョブを直接実行してテストする

```sh
x cron exec myjob
```

例: ジョブの最新実行の詳細を表示する

```sh
x cron history myjob
```

例: 指定したタイムスタンプの実行詳細を表示する

```sh
x cron history myjob 1715673705
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x cron add](/ja/mod/cron/add.md) | cron ジョブを追加する |
| [x cron rm](/ja/mod/cron/rm.md) | 名前を指定してジョブを削除する |
| [x cron ls](/ja/mod/cron/ls.md) | 現在の名前空間のすべてのジョブを一覧表示する（TSV: name pattern desc once last_start last_end last_status last_exit_code cmd） |
| [x cron match](/ja/mod/cron/match.md) | 指定した時刻が cron 式に一致するかテストする（デフォルトは現在時刻を使用） |
| [x cron tz](/ja/mod/cron/tz.md) | ジョブのスケジュールタイムゾーンを設定する |
| [x cron run](/ja/mod/cron/run.md) | cron デーモンをフォアグラウンドで実行する（ループし、毎分チェックして一致するジョブを起動） |
| [x cron runonce](/ja/mod/cron/runonce.md) | 現在の時刻に一致するすべてのジョブを一度だけ実行する（ループなし） |
| [x cron history](/ja/mod/cron/history.md) | cron ジョブの実行詳細を表示する（タイムスタンプを省略すると最新を表示） |
| [x cron exec](/ja/mod/cron/exec.md) | 指定したジョブのコマンドを直接実行する（テストのため cron の時刻一致は無視） |
| [x cron service](/ja/mod/cron/service.md) | cron デーモンを管理する |
