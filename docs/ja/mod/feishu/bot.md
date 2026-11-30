---
url: /ja/mod/feishu/bot.md
---
# x feishu bot

Feishu グループボット（Webhook）を使用してメッセージを送信する

## サブコマンド

| 名前 | 説明 |
| ------- | ------- |
| [x feishu bot send](#x-feishu-bot-send) | Feishu グループボット（Webhook）を使用してメッセージを送信する |


### x feishu bot send

Feishu グループボット（Webhook）を使用してメッセージを送信する


- **使用例**:

Webhook を使用して Feishu にテキストメッセージを送信する

```sh
x feishu bot send --text "x-cmd 新版本发布成功"
```

タイトルが「Demo of Feishu」のメッセージが送信され、「https://x-cmd.com/mod/feishu」へのリンクが含まれます

```sh
x feishu bot send --richtext   \
  --title "Demo of Feishu" \
  --text "Welcome to x-cmd's website for details:" \
  --url "website" "https://x-cmd.com/mod/feishu"

```

- **サブコマンド**:


| 名前 | 説明 |
| ------- | ------- |
| [x feishu bot send --raw](#x-feishu-bot-send-raw) | 生の JSON データを送信する |
| [x feishu bot send --text](#x-feishu-bot-send-text) | テキストメッセージを送信する |
| [x feishu bot send --richtext](#x-feishu-bot-send-richtext) | テキスト、画像、ハイパーリンクからなるリッチテキストメッセージを送信する |
| [x feishu bot send --image](#x-feishu-bot-send-image) | 画像メッセージを送信する |
| [x feishu bot send --share_chat](#x-feishu-bot-send-share-chat) | グループ名刺を共有する |


### x feishu bot send --raw

生の JSON データを送信する


- **使用例**:

テキストメッセージを Feishu グループに送信する

```sh
x feishu send --raw - <<A
  {
      "msgtype": "text",
      "text": {
          "content": "<content>"
      }
  }
  A
```

ファイルから JSON データを読み込み、メッセージを送信する

```sh
cat markdown.json | x feishu send --raw -
```

- **使用方法**:

```sh
x feishu bot send --raw <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | 送信された生の JSON メッセージ内容。"-" を使うと標準入力から JSON データを読み取れます |


### x feishu bot send --text

テキストメッセージを送信する


- **使用例**:

テキストメッセージを Feishu グループに送信する

```sh
x feishu send --text "x-cmd 新版本发布成功"
```

- **使用方法**:

```sh
x feishu bot send --text <#1>
```

- **引数**:


| 引数 | 説明 |
| ------- | ------- |
| `#1` | メッセージの内容 |


### x feishu bot send --richtext

テキスト、画像、ハイパーリンクからなるリッチテキストメッセージを送信する


- **使用例**:

タイトルが "Demo of Feishu" で、"https://x-cmd.com/mod/feishu" へのリンクを含むメッセージが送信されます

```sh
x feishu send --richtext   \
  --title "Demo of Feishu" \
  --text "Welcome to x-cmd's website for details:" \
  --url "website" "https://x-cmd.com/mod/feishu"

```

- **使用方法**:

```sh
x feishu bot send --richtext
```

### x feishu bot send --image

画像メッセージを送信する


- **使用例**:

ローカルの画像を自分の Feishu に送信する

```sh
x feishu send --image --image_key "img_v2_41d7c836-04c1-4632-8ec6-4603707c098g"
```

- **使用方法**:

```sh
x feishu bot send --image
```

### x feishu bot send --share_chat

グループ名刺を共有する



::: tip
チャット ID の取得方法: https://open.feishu.cn/document/server-docs/group/chat/chat-id-description
:::


- **使用例**:

グループ名刺を自分の Feishu に送信する

```sh
x feishu send --share_chat --chat_id "oc_188b4521bd02781bef7928bf159d7f11"
```

- **使用方法**:

```sh
x feishu bot send --share_chat
```