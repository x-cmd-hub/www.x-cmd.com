---
url: /ja/mod/telegram/bot.md
---
# x telegram bot

Telegram グループボットを使ってメッセージを送信する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x telegram bot send](#x-telegram-bot-send) | Telegram グループボットを使ってメッセージを送信する |
| [x telegram bot service](#x-telegram-bot-service) | ゲートウェイサービスの管理 |
| [x telegram bot data](#x-telegram-bot-data) | Telegram ボットのデータファイルを管理する |


### x telegram bot send

Telegram グループボットを使ってメッセージを送信する


- **使用例**:

テキストメッセージを Telegram グループに送信する

```sh
x telegram bot send --text "x-cmd v1.0 released successfully"
```

テキストメッセージを Telegram チャンネルに送信する

```sh
x telegram bot send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

テキストメッセージを送信してデータファイルに保存する

```sh
x telegram bot send --text --chatid "-967810017" --fp "x-cmd v1.0 released successfully"
```

a.png の画像を Telegram グループに送信する

```sh
x telegram bot send --image --chatid "-967810017" --file_path ./a.png
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x telegram bot send --text](#x-telegram-bot-send-text) | テキストメッセージを送信する |
| [x telegram bot send --raw](#x-telegram-bot-send-raw) | 生の JSON を送信する |
| [x telegram bot send --contact](#x-telegram-bot-send-contact) | 電話連絡先を送信する |
| [x telegram bot send --dice](#x-telegram-bot-send-dice) | ランダムな数値を表示するアニメーション絵文字を送信する |
| [x telegram bot send --location](#x-telegram-bot-send-location) | 位置を送信する |
| [x telegram bot send --venue](#x-telegram-bot-send-venue) | 場所の説明を付けた地図上の位置を送信する |
| [x telegram bot send --poll](#x-telegram-bot-send-poll) | アンケートメッセージを送信する |
| [x telegram bot send --stop_poll](#x-telegram-bot-send-stop-poll) | アンケートを停止する |
| [x telegram bot send --image](#x-telegram-bot-send-image) | 画像メッセージを送信する |
| [x telegram bot send --file](#x-telegram-bot-send-file) | 一般的なファイルメッセージを送信する |
| [x telegram bot send --video_note](#x-telegram-bot-send-video-note) | ビデオノートメッセージを送信する |
| [x telegram bot send --video](#x-telegram-bot-send-video) | ビデオメッセージを送信する |
| [x telegram bot send --audio](#x-telegram-bot-send-audio) | 音声メッセージを送信する |
| [x telegram bot send --voice](#x-telegram-bot-send-voice) | ボイスメッセージを送信する |
| [x telegram bot send --animation](#x-telegram-bot-send-animation) | アニメーションメッセージを送信する（GIF または音声なし H.264/MPEG-4 AVC 動画） |


### x telegram bot send --text

テキストメッセージを送信する


- **使用例**:

テキストメッセージを Telegram グループに送信する

```sh
x telegram bot send --text "x-cmd v1.0 released successfully"
```

テキストメッセージを Telegram グループに送信する

```sh
x telegram bot send --text --chatid "-967810017" "x-cmd v1.0 released successfully"
```

テキストメッセージを Telegram チャンネルに送信する

```sh
x telegram bot send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

テキストメッセージを送信してデータファイルに保存する

```sh
x telegram bot send --text --chatid "-967810017" --fp "x-cmd v1.0 released successfully"
```

- **使用方法**:

```sh
x telegram bot send --text [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | Markdown テキストのメッセージ内容 |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--chatid` | 対象チャットの固有識別子、または対象チャンネルのユーザー名（@channelusername 形式） |
| `--token` | 指定したグループボットがメッセージ送信に使用するトークン |
| `--pipe`, `-p` | パイプからの内容を取得するよう指定する |
| `--fp` | 送信したメッセージ内容をデータファイルに記録する |


### x telegram bot send --raw

生の JSON を送信する


- **使用例**:

テキストメッセージを Telegram グループに送信する

```sh
x telegram bot send raw - <<A
  {
      "chat_id": "-790401234",
      "text": "hello"
  }
  A
```

- **使用方法**:

```sh
x telegram bot send --raw [FLAGS] <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 送信された元の JSON メッセージ内容。「-」を使うと標準入力から JSON データを読み取れます |


- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--msg_type` | メッセージタイプを指定する |
| `--token` | 指定したグループボットがメッセージ送信に使用するトークン |


### x telegram bot send --contact

電話連絡先を送信する


- **使用例**:

電話連絡先を Telegram グループに送信する

```sh
x telegram bot send --contact --chatid "-967810017" --phone_number "123456789" --first_name "x-cmd"
```

- **使用方法**:

```sh
x telegram bot send --contact [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--phone_number` | 連絡先の電話番号 |
| `--first_name` | 連絡先の名 |
| `--chatid` | 対象チャットの固有識別子、または対象チャンネルのユーザー名（@channelusername 形式） |
| `--token` | 指定したグループボットがメッセージ送信に使用するトークン |
| `--fp` | 送信したメッセージ内容をデータファイルに記録する |


### x telegram bot send --dice

ランダムな数値を表示するアニメーション絵文字を送信する


- **使用例**:

ランダムな数値を表示するアニメーション絵文字を送信する

```sh
x telegram bot send --dice --chatid "-967810017"
```

- **使用方法**:

```sh
x telegram bot send --dice [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--chatid` | 対象チャットの固有識別子、または対象チャンネルのユーザー名（@channelusername 形式） |
| `--token` | 指定したグループボットがメッセージ送信に使用するトークン |
| `--fp` | 送信したメッセージ内容をデータファイルに記録する |


### x telegram bot send --location

位置を送信する


- **使用例**:

緯度 52、经度 53 の地図上の位置を Telegram グループに送信する

```sh
x telegram bot send --location --chatid "-967810017" --latitude "52" --longitude "53"
```

- **使用方法**:

```sh
x telegram bot send --location [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--latitude` | その位置の緯度 |
| `--longitude` | その位置の経度 |
| `--chatid` | 対象チャットの固有識別子、または対象チャンネルのユーザー名（@channelusername 形式） |
| `--token` | 指定したグループボットがメッセージ送信に使用するトークン |
| `--fp` | 送信したメッセージ内容をデータファイルに記録する |


### x telegram bot send --venue

場所の説明を付けた地図上の位置を送信する


- **使用例**:

場所の説明を付けた位置を Telegram グループに送信する

```sh
x telegram bot send --venue --chatid "-967810017" --title "Starbucks" --address "123 Main Street" --latitude "52" --longitude "53"
```

- **使用方法**:

```sh
x telegram bot send --venue [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--title` | その場所の名称 |
| `--address` | その場所の住所 |
| `--latitude` | その位置の緯度 |
| `--longitude` | その位置の経度 |
| `--chatid` | 対象チャットの固有識別子、または対象チャンネルのユーザー名（@channelusername 形式） |
| `--token` | 指定したグループボットがメッセージ送信に使用するトークン |
| `--fp` | 送信したメッセージ内容をデータファイルに記録する |


### x telegram bot send --poll

アンケートメッセージを送信する


- **使用例**:

アンケートを Telegram グループに送信する

```sh
x telegram bot send --poll --chatid "-967810017" --question "A Test" --options test1,test2
```

- **使用方法**:

```sh
x telegram bot send --poll [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--question` | アンケートの質問（1〜300文字） |
| `--options` | 2〜10個の回答オプションのリスト |
| `--chatid` | 対象チャットの固有識別子、または対象チャンネルのユーザー名（@channelusername 形式） |
| `--token` | 指定したグループボットがメッセージ送信に使用するトークン |
| `--fp` | 送信したメッセージ内容をデータファイルに記録する |


### x telegram bot send --stop_poll

アンケートを停止する


- **使用方法**:

```sh
x telegram bot send --stop_poll [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--message_id` | アンケートを含む元のメッセージの識別子 |
| `--chatid` | 対象チャットの固有識別子、または対象チャンネルのユーザー名（@channelusername 形式） |
| `--token` | 指定したグループボットがメッセージ送信に使用するトークン |
| `--fp` | 送信したメッセージ内容をデータファイルに記録する |


### x telegram bot send --image

画像メッセージを送信する


- **使用例**:

a.png の画像を Telegram グループに送信する

```sh
x telegram bot send --image --chatid "-967810017" --file_path ./a.png
```

画像を送信してデータファイルに保存する

```sh
x telegram bot send --image --chatid "-967810017" --fp --file_path ./a.png
```

- **使用方法**:

```sh
x telegram bot send --image [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--file_path` | ファイルパス |
| `--chatid` | 対象チャットの固有識別子、または対象チャンネルのユーザー名（@channelusername 形式） |
| `--token` | 指定したグループボットがメッセージ送信に使用するトークン |
| `--fp` | ファイルのローカルコピーを保存し、そのパスをデータファイルに記録する |


### x telegram bot send --file

一般的なファイルメッセージを送信する


- **使用例**:

a.txt ファイルを Telegram グループに送信する

```sh
x telegram bot send --file --chatid "-967810017" --file_path ./a.txt
```

ファイルを送信してデータファイルに保存する

```sh
x telegram bot send --file --chatid "-967810017" --fp --file_path ./a.txt
```

- **使用方法**:

```sh
x telegram bot send --file [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--file_path` | ファイルパス |
| `--chatid` | 対象チャットの固有識別子、または対象チャンネルのユーザー名（@channelusername 形式） |
| `--token` | 指定したグループボットがメッセージ送信に使用するトークン |
| `--fp` | ファイルのローカルコピーを保存し、そのパスをデータファイルに記録する |


### x telegram bot send --video_note

ビデオノートメッセージを送信する


- **使用例**:

a.mp4 のビデオノートを Telegram グループに送信する

```sh
x telegram bot send --video_note --chatid "-967810017" --file_path ./a.mp4
```

ビデオノートを送信してデータファイルに保存する

```sh
x telegram bot send --video_note --chatid "-967810017" --fp --file_path ./a.mp4
```

- **使用方法**:

```sh
x telegram bot send --video_note [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--file_path` | ファイルパス |
| `--chatid` | 対象チャットの固有識別子、または対象チャンネルのユーザー名（@channelusername 形式） |
| `--token` | 指定したグループボットがメッセージ送信に使用するトークン |
| `--fp` | ファイルのローカルコピーを保存し、そのパスをデータファイルに記録する |


### x telegram bot send --video

ビデオメッセージを送信する


- **使用例**:

a.mp4 の動画を Telegram グループに送信する

```sh
x telegram bot send --video --chatid "-967810017" --file_path ./a.mp4
```

動画を送信してデータファイルに保存する

```sh
x telegram bot send --video --chatid "-967810017" --fp --file_path ./a.mp4
```

- **使用方法**:

```sh
x telegram bot send --video [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--file_path` | ファイルパス |
| `--chatid` | 対象チャットの固有識別子、または対象チャンネルのユーザー名（@channelusername 形式） |
| `--token` | 指定したグループボットがメッセージ送信に使用するトークン |
| `--fp` | ファイルのローカルコピーを保存し、そのパスをデータファイルに記録する |


### x telegram bot send --audio

音声メッセージを送信する


- **使用例**:

a.mp4 の音声を Telegram グループに送信する

```sh
x telegram bot send --audio --chatid "-967810017" --file_path ./a.mp4
```

音声を送信してデータファイルに保存する

```sh
x telegram bot send --audio --chatid "-967810017" --fp --file_path ./a.mp4
```

- **使用方法**:

```sh
x telegram bot send --audio [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--file_path` | ファイルパス |
| `--chatid` | 対象チャットの固有識別子、または対象チャンネルのユーザー名（@channelusername 形式） |
| `--token` | 指定したグループボットがメッセージ送信に使用するトークン |
| `--fp` | ファイルのローカルコピーを保存し、そのパスをデータファイルに記録する |


### x telegram bot send --voice

ボイスメッセージを送信する


- **使用例**:

a.mp4 のボイスメッセージを Telegram グループに送信する

```sh
x telegram bot send voice --chatid "-967810017" --file_path ./a.mp4
```

ボイスメッセージを送信してデータファイルに保存する

```sh
x telegram bot send --voice --chatid "-967810017" --fp --file_path ./a.mp4
```

- **使用方法**:

```sh
x telegram bot send --voice [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--file_path` | ファイルパス |
| `--chatid` | 対象チャットの固有識別子、または対象チャンネルのユーザー名（@channelusername 形式） |
| `--token` | 指定したグループボットがメッセージ送信に使用するトークン |
| `--fp` | ファイルのローカルコピーを保存し、そのパスをデータファイルに記録する |


### x telegram bot send --animation

アニメーションメッセージを送信する（GIF または音声なし H.264/MPEG-4 AVC 動画）


- **使用例**:

a.gif アニメーションファイルを Telegram グループに送信する

```sh
x telegram bot send --animation --chatid "-967810017" --file_path ./a.gif
```

アニメーションを送信してデータファイルに保存する

```sh
x telegram bot send --animation --chatid "-967810017" --fp --file_path ./a.gif
```

- **使用方法**:

```sh
x telegram bot send --animation [FLAGS]
```

- **フラグ**:


| 名前・短縮形 | 説明 |
| ------- | ------- |
| `--file_path` | ファイルパス |
| `--chatid` | 対象チャットの固有識別子、または対象チャンネルのユーザー名（@channelusername 形式） |
| `--token` | 指定したグループボットがメッセージ送信に使用するトークン |
| `--fp` | ファイルのローカルコピーを保存し、そのパスをデータファイルに記録する |


### x telegram bot service

ゲートウェイサービスの管理


- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x telegram bot service start](#x-telegram-bot-service-start) | ゲートウェイサービスを開始する |
| [x telegram bot service stop](#x-telegram-bot-service-stop) | ゲートウェイサービスを停止する |
| [x telegram bot service status](#x-telegram-bot-service-status) | ゲートウェイサービスの状態を表示 + ゲートウェイをプローブ |
| [x telegram bot service log](#x-telegram-bot-service-log) | ゲートウェイサービスのログを表示する |


### x telegram bot service start

ゲートウェイサービスを開始する


- **使用方法**:

```sh
x telegram bot service start
```

### x telegram bot service stop

ゲートウェイサービスを停止する


- **使用方法**:

```sh
x telegram bot service stop
```

### x telegram bot service status

ゲートウェイサービスの状態を表示 + ゲートウェイをプローブ


- **使用方法**:

```sh
x telegram bot service status
```

### x telegram bot service log

ゲートウェイサービスのログを表示する


- **使用方法**:

```sh
x telegram bot service log
```

### x telegram bot data

Telegram ボットのデータファイルを管理する


- **使用例**:

指定したチャットのデータファイルパスを表示する

```sh
x telegram bot data which <chat_id>
```

送信済みメッセージの記録を出力する

```sh
x telegram bot data get <chat_id>
```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x telegram bot data get](#x-telegram-bot-data-get) | 送信済みメッセージの記録を出力する |


### x telegram bot data get

送信済みメッセージの記録を出力する


- **使用例**:

指定したチャットの送信済みメッセージの記録を出力する

```sh
x telegram bot data get <chat_id>
```

- **使用方法**:

```sh
x telegram bot data get <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | チャット ID |
