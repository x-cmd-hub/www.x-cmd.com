---
url: /ja/mod/cron/service.md
---
# x cron service

cron デーモンを管理する


::: tip
デーモンが予期せず停止しましたか？x cron service status で確認し、service log でログを確認してください
:::


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x cron service start](#x-cron-service-start) | cron デーモンを起動する |
| [x cron service stop](#x-cron-service-stop) | cron デーモンを停止する |
| [x cron service restart](#x-cron-service-restart) | cron デーモンを再起動する |
| [x cron service status](#x-cron-service-status) | cron デーモンの状態を表示する |
| [x cron service log](#x-cron-service-log) | cron デーモンのログを表示する |
| [x cron service run](#x-cron-service-run) | cron デーモンをフォアグラウンドで実行する（出力はログにリダイレクト） |


### x cron service start

cron デーモンを起動する


- **使用方法**:

```sh
x cron service start
```

### x cron service stop

cron デーモンを停止する


- **使用方法**:

```sh
x cron service stop
```

### x cron service restart

cron デーモンを再起動する


- **使用方法**:

```sh
x cron service restart
```

### x cron service status

cron デーモンの状態を表示する


- **使用方法**:

```sh
x cron service status
```

### x cron service log

cron デーモンのログを表示する


- **使用方法**:

```sh
x cron service log [OPTIONS] [FLAGS]
```

- **オプション**:


| 名前・短縮形 | 既定値 | 説明 |
| ------- | ------- | ------- |
| `-n` |  | 最後の N 行のログを出力する |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `-f` | ログ出力を継続的に追跡する |


### x cron service run

cron デーモンをフォアグラウンドで実行する（出力はログにリダイレクト）


- **使用方法**:

```sh
x cron service run
```