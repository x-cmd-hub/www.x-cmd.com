---
url: /ja/mod/worker.md
---
# x worker

バックグラウンドのワーカープロセスマネージャー。起動、停止照会、生死確認、一覧表示に対応します。

名前空間と名前でワーカーを分離し、プロセスフィンガープリントで生存を確認します。


::: tip 三者の違い: worker は常駐バックグラウンドプロセス（デーモンなど）、bgjob は一回限りのバックグラウンドジョブ、cron は繰り返しの定期タスクです。
詳しい比較については x bgjob --help を参照してください。
:::


## 使用例

例: mytask という名前のバックグラウンドワーカーを起動する

```sh
x worker run --name mytask -- my_command arg1
```

例: mytask という名前のバックグラウンドワーカーを停止する

```sh
x worker stop --name mytask
```

例: ワーカーが生きているか確認する

```sh
x worker isalive --name mytask
```

例: ワーカー情報を表示する（PID、起動時間、状態）

```sh
x worker info --name mytask
```

例: すべてのワーカーを一覧表示する

```sh
x worker ls
```

例: カスタム名前空間でワーカーを起動する

```sh
x worker run --ns myapp --name worker1 -- my_script.sh
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x worker run](/ja/mod/worker/run.md) | バックグラウンドのワーカープロセスを起動する |
| [x worker stop](/ja/mod/worker/stop.md) | 指定したワーカープロセスを停止し、状態ファイルを削除する |
| [x worker isalive](/ja/mod/worker/isalive.md) | 指定したワーカープロセスがまだ実行中か確認する |
| [x worker info](/ja/mod/worker/info.md) | ワーカーの詳細を表示する |
| [x worker ls](/ja/mod/worker/ls.md) | すべてのワーカーを一覧表示する |
