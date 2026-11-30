---
url: /mod/feishu/bot.md
---
# x feishu bot

Send messages using Feishu group bot (webhook)

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x feishu bot send](#x-feishu-bot-send) | Send messages using Feishu group bot (webhook) |


### x feishu bot send

Send messages using Feishu group bot (webhook)


- **Examples**:

Send text messages to Feishu via Webhook

```sh
x feishu bot send --text "x-cmd 新版本发布成功"
```

A message with the title "Demo of Feishu" will be sent, linking to "https://x-cmd.com/mod/feishu"

```sh
x feishu bot send --richtext   \
  --title "Demo of Feishu" \
  --text "Welcome to x-cmd's website for details:" \
  --url "website" "https://x-cmd.com/mod/feishu"

```

- **Sub Commands**:


| Name | Description |
| ------- | ------- |
| [x feishu bot send --raw](#x-feishu-bot-send-raw) | send raw json |
| [x feishu bot send --text](#x-feishu-bot-send-text) | Send text type messages |
| [x feishu bot send --richtext](#x-feishu-bot-send-richtext) | Send a rich text message composed of text, images, and hyperlinks |
| [x feishu bot send --image](#x-feishu-bot-send-image) | Send image type messages |
| [x feishu bot send --share_chat](#x-feishu-bot-send-share-chat) | Share group business cards |


### x feishu bot send --raw

send raw json


- **Examples**:

Send text type messages to Feishu group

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

Reading JSON data from a file and sending a message

```sh
cat markdown.json | x feishu send --raw -
```

- **Usage**:

```sh
x feishu bot send --raw <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The original JSON message content that was sent. You can read JSON data from standard input using "-" |


### x feishu bot send --text

Send text type messages


- **Examples**:

Send text type messages to Feishu group

```sh
x feishu send --text "x-cmd 新版本发布成功"
```

- **Usage**:

```sh
x feishu bot send --text <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The content of the message |


### x feishu bot send --richtext

Send a rich text message composed of text, images, and hyperlinks


- **Examples**:

A message with the title "Demo of Feishu" will be sent, linking to "https://x-cmd.com/mod/feishu"

```sh
x feishu send --richtext   \
  --title "Demo of Feishu" \
  --text "Welcome to x-cmd's website for details:" \
  --url "website" "https://x-cmd.com/mod/feishu"

```

- **Usage**:

```sh
x feishu bot send --richtext
```

### x feishu bot send --image

Send image type messages


- **Examples**:

Send local image to your Feishu

```sh
x feishu send --image --image_key "img_v2_41d7c836-04c1-4632-8ec6-4603707c098g"
```

- **Usage**:

```sh
x feishu bot send --image
```

### x feishu bot send --share_chat

Share group business cards



::: tip
Instructions for Obtaining the chat ID: https://open.feishu.cn/document/server-docs/group/chat/chat-id-description
:::


- **Examples**:

Send a group business card to your Feishu

```sh
x feishu send --share_chat --chat_id "oc_188b4521bd02781bef7928bf159d7f11"
```

- **Usage**:

```sh
x feishu bot send --share_chat
```