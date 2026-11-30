---
url: /de/mod/feishu/bot.md
---
# x feishu bot

Nachrichten mit dem Feishu-Gruppenbot (Webhook) senden

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x feishu bot send](#x-feishu-bot-send) | Nachrichten mit dem Feishu-Gruppenbot (Webhook) senden |


### x feishu bot send

Nachrichten mit dem Feishu-Gruppenbot (Webhook) senden


- **Beispiele**:

Textnachrichten über Webhook an Feishu senden

```sh
x feishu bot send --text "x-cmd 新版本发布成功"
```

Eine Nachricht mit dem Titel "Demo of Feishu" wird gesendet, die auf "https://x-cmd.com/mod/feishu" verweist

```sh
x feishu bot send --richtext   \
  --title "Demo of Feishu" \
  --text "Welcome to x-cmd's website for details:" \
  --url "website" "https://x-cmd.com/mod/feishu"

```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x feishu bot send --raw](#x-feishu-bot-send-raw) | Roh-JSON-Daten senden |
| [x feishu bot send --text](#x-feishu-bot-send-text) | Textnachrichten senden |
| [x feishu bot send --richtext](#x-feishu-bot-send-richtext) | Eine Rich-Text-Nachricht aus Text, Bildern und Hyperlinks senden |
| [x feishu bot send --image](#x-feishu-bot-send-image) | Bildnachrichten senden |
| [x feishu bot send --share_chat](#x-feishu-bot-send-share-chat) | Gruppenkarten teilen |


### x feishu bot send --raw

Roh-JSON-Daten senden


- **Beispiele**:

Textnachrichten an die Feishu-Gruppe senden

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

JSON-Daten aus einer Datei lesen und eine Nachricht senden

```sh
cat markdown.json | x feishu send --raw -
```

- **Verwendung**:

```sh
x feishu bot send --raw <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der gesendete originale JSON-Nachrichteninhalt. Mit "-" können Daten aus der Standardeingabe gelesen werden |


### x feishu bot send --text

Textnachrichten senden


- **Beispiele**:

Textnachrichten an die Feishu-Gruppe senden

```sh
x feishu send --text "x-cmd 新版本发布成功"
```

- **Verwendung**:

```sh
x feishu bot send --text <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der Inhalt der Nachricht |


### x feishu bot send --richtext

Eine Rich-Text-Nachricht aus Text, Bildern und Hyperlinks senden


- **Beispiele**:

Es wird eine Nachricht mit dem Titel "Demo of Feishu" gesendet, die auf "https://x-cmd.com/mod/feishu" verweist

```sh
x feishu send --richtext   \
  --title "Demo of Feishu" \
  --text "Welcome to x-cmd's website for details:" \
  --url "website" "https://x-cmd.com/mod/feishu"

```

- **Verwendung**:

```sh
x feishu bot send --richtext
```

### x feishu bot send --image

Bildnachrichten senden


- **Beispiele**:

Lokales Bild an das eigene Feishu senden

```sh
x feishu send --image --image_key "img_v2_41d7c836-04c1-4632-8ec6-4603707c098g"
```

- **Verwendung**:

```sh
x feishu bot send --image
```

### x feishu bot send --share_chat

Gruppenkarten teilen



::: tip
Anleitung zum Ermitteln der Chat-ID: https://open.feishu.cn/document/server-docs/group/chat/chat-id-description
:::


- **Beispiele**:

Eine Gruppenkarte an das eigene Feishu senden

```sh
x feishu send --share_chat --chat_id "oc_188b4521bd02781bef7928bf159d7f11"
```

- **Verwendung**:

```sh
x feishu bot send --share_chat
```