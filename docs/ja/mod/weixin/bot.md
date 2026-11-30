---
url: /ja/mod/weixin/bot.md
---
# x weixin bot

WeChat ボットの機能

## 使用例

WeChat ボットにテキストメッセージを送信

```sh
x weixin bot send --text "Hello from WeChat bot"
```

WeChat ボットに画像を送信

```sh
x weixin bot send --image /path/to/image.jpg
```

WeChat ボットにファイルを送信

```sh
x weixin bot send --file /path/to/file.pdf
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x weixin bot send](#x-weixin-bot-send) | WeChat ボットにメッセージを送信 |
| [x weixin bot service](#x-weixin-bot-service) | ゲートウェイサービスの管理 |
| [x weixin bot data](#x-weixin-bot-data) | WeChat ボットのチャットデータを取得 |


### x weixin bot send

WeChat ボットにメッセージを送信


- **使用例**:

WeChat ボットにテキストメッセージを送信

```sh
x weixin send --text "Hello from WeChat bot"
```

WeChat ボットに画像を送信

```sh
x weixin send --image /path/to/image.jpg
```

WeChat ボットにファイルを送信

```sh
x weixin send --file /path/to/file.pdf
```

- **使用方法**:

```sh
x weixin bot send
```

### x weixin bot service

ゲートウェイサービスの管理


- **使用例**:

例: メッセージの監視を開始

```sh
x weixin service start
```

例: ゲートウェイサービスを停止

```sh
x weixin service stop
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x weixin bot service start](#x-weixin-bot-service-start) | ゲートウェイサービスを開始 |
| [x weixin bot service stop](#x-weixin-bot-service-stop) | ゲートウェイサービスを停止 |
| [x weixin bot service restart](#x-weixin-bot-service-restart) | ゲートウェイサービスを再起動 |
| [x weixin bot service status](#x-weixin-bot-service-status) | ゲートウェイサービスの状態表示とゲートウェイの疎通確認 |
| [x weixin bot service log](#x-weixin-bot-service-log) | ゲートウェイサービスのログを表示 |


### x weixin bot service start

ゲートウェイサービスを開始


- **使用方法**:

```sh
x weixin bot service start
```

### x weixin bot service stop

ゲートウェイサービスを停止


- **使用方法**:

```sh
x weixin bot service stop
```

### x weixin bot service restart

ゲートウェイサービスを再起動


- **使用方法**:

```sh
x weixin bot service restart
```

### x weixin bot service status

ゲートウェイサービスの状態表示とゲートウェイの疎通確認


- **使用方法**:

```sh
x weixin bot service status
```

### x weixin bot service log

ゲートウェイサービスのログを表示


- **使用方法**:

```sh
x weixin bot service log
```

### x weixin bot data

WeChat ボットのチャットデータを取得


- **使用例**:

データファイルのパスを表示

```sh
x weixin bot data which
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x weixin bot data which](#x-weixin-bot-data-which) | データファイルのパスを表示 |


### x weixin bot data which

データファイルのパスを表示


- **使用方法**:

```sh
x weixin bot data which
```