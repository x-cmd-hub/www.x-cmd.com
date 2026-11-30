---
url: /ja/mod/service.md
---
# x service

システムのサービス（起動、停止、再起動、状態確認）の管理を行います。

サービスログの表示、稼働状態のチェック、サービスの

一時停止/再開に対応しています。


::: tip サービス名には .service のサフィックスがあってもなくても構いません。
log サブコマンドでサービスのリアルタイムログ出力を確認できます。
:::


## 使用例

例: nginx サービスを起動する

```sh
x service start nginx
```

例: nginx サービスを停止する

```sh
x service stop nginx
```

例: nginx サービスを再起動する

```sh
x service restart nginx
```

例: nginx サービスの状態を確認する

```sh
x service status nginx
```

例: nginx サービスのログを表示する

```sh
x service log nginx
```

例: nginx サービスが稼働しているか確認する

```sh
x service isalive nginx
```

例: nginx サービスを一時停止する

```sh
x service pause nginx
```

例: nginx サービスを再開する

```sh
x service resume nginx
```

例: myservice を自動起動に登録する

```sh
x service install myservice
```

例: myservice を自動起動から削除する

```sh
x service uninstall myservice
```

## 使用方法

```sh
x service [SUB_COMMAND] <#1>
```

## 引数

| 引数 | 説明 |
| ------- | ------- |
| `#1` | サービス名 |


## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x service start](/ja/mod/service/start.md) | 指定したサービスを開始する |
| [x service stop](/ja/mod/service/stop.md) | 指定したサービスを停止する |
| [x service restart](/ja/mod/service/restart.md) | 指定したサービスを再起動する |
| [x service status](/ja/mod/service/status.md) | サービスの状態を表示する |
| [x service log](/ja/mod/service/log.md) | サービスのログを表示する |
| [x service isalive](/ja/mod/service/isalive.md) | サービスが稼働しているか確認する |
| [x service pause](/ja/mod/service/pause.md) | サービスを一時停止する |
| [x service resume](/ja/mod/service/resume.md) | 一時停止中のサービスを再開する |
| [x service rm](/ja/mod/service/rm.md) | サービスを削除する |
| [x service install](/ja/mod/service/install.md) | サービスを自動起動に登録する（launchd plist または systemd unit を生成） |
| [x service uninstall](/ja/mod/service/uninstall.md) | サービスを自動起動から削除する |
