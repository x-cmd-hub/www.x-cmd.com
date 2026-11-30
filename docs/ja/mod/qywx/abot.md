---
url: /ja/mod/qywx/abot.md
---
# x qywx abot

WXwork インテリジェントボットを使ってメッセージを送信し、リスナサービスを管理する

## 使用例

インテリジェントボットを使ってテキストメッセージを送信する

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

インテリジェントボットのリスナサービスを開始する

```sh
x qywx abot service start
```

指定したチャットのデータファイルパスを表示する

```sh
x qywx abot data which <chat_id>
```

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x qywx abot send](#x-qywx-abot-send) | WXwork インテリジェントボットを使ってメッセージを送信する |
| [x qywx abot service](#x-qywx-abot-service) | インテリジェントボットのリスナサービスを管理する |
| [x qywx abot data](#x-qywx-abot-data) | インテリジェントボットのデータファイルを管理する |


### x qywx abot send

WXwork インテリジェントボットを使ってメッセージを送信する


- **使用例**:

指定したチャットにテキストメッセージを送信する

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

指定したチャットに画像メッセージを送信する

```sh
x qywx abot send --image --chatid <chat_id> /path/to/image.png
```

指定したチャットにファイルを送信する

```sh
x qywx abot send --file --chatid <chat_id> /path/to/file.pdf
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x qywx abot send --text](#x-qywx-abot-send-text) | テキストメッセージを送信する |
| [x qywx abot send --image](#x-qywx-abot-send-image) | 画像メッセージを送信する |
| [x qywx abot send --file](#x-qywx-abot-send-file) | ファイルを送信する |


### x qywx abot send --text

テキストメッセージを送信する


- **使用方法**:

```sh
x qywx abot send --text [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | チャット ID |
| `--chat_type` 0&#124;1&#124;2 | チャット種別。1: 個人チャット; 2: グループチャット; 0 または未指定: 互換 |


### x qywx abot send --image

画像メッセージを送信する


- **使用方法**:

```sh
x qywx abot send --image [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | チャット ID |
| `--chat_type` 0&#124;1&#124;2 | チャット種別。1: 個人チャット; 2: グループチャット; 0 または未指定: 互換 |


### x qywx abot send --file

ファイルを送信する


- **使用方法**:

```sh
x qywx abot send --file [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | チャット ID |
| `--chat_type` 0&#124;1&#124;2 | チャット種別。1: 個人チャット; 2: グループチャット; 0 または未指定: 互換 |


### x qywx abot service

インテリジェントボットのリスナサービスを管理する


- **使用例**:

リスナサービスを開始する

```sh
x qywx abot service start
```

リスナサービスを停止する

```sh
x qywx abot service stop
```

サービスの状態を確認する

```sh
x qywx abot service status
```

サービスのログを表示する

```sh
x qywx abot service log <chat_id>
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x qywx abot service start](#x-qywx-abot-service-start) | インテリジェントボットのリスナサービスを開始する |
| [x qywx abot service stop](#x-qywx-abot-service-stop) | インテリジェントボットのリスナサービスを停止する |
| [x qywx abot service restart](#x-qywx-abot-service-restart) | インテリジェントボットのリスナサービスを再起動する |
| [x qywx abot service status](#x-qywx-abot-service-status) | インテリジェントボットのリスナサービスの状態を表示する |
| [x qywx abot service log](#x-qywx-abot-service-log) | インテリジェントボットのリスナサービスのログを表示する |


### x qywx abot service start

インテリジェントボットのリスナサービスを開始する


- **使用方法**:

```sh
x qywx abot service start
```

### x qywx abot service stop

インテリジェントボットのリスナサービスを停止する


- **使用方法**:

```sh
x qywx abot service stop
```

### x qywx abot service restart

インテリジェントボットのリスナサービスを再起動する


- **使用方法**:

```sh
x qywx abot service restart
```

### x qywx abot service status

インテリジェントボットのリスナサービスの状態を表示する


- **使用方法**:

```sh
x qywx abot service status
```

### x qywx abot service log

インテリジェントボットのリスナサービスのログを表示する


- **使用方法**:

```sh
x qywx abot service log
```

### x qywx abot data

インテリジェントボットのデータファイルを管理する


- **使用例**:

指定したチャットのデータファイルパスを表示する

```sh
x qywx abot data which <chat_id>
```

- **使用方法**:

```sh
x qywx abot data
```