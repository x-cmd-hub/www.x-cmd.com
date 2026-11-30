---
url: /mod/dingtalk/bot.md
---
# x dingtalk bot

Send messages using a Dingtalk group bot

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x dingtalk bot send](#x-dingtalk-bot-send) | Send messages using a Dingtalk group bot |


### x dingtalk bot send

Send messages using a Dingtalk group bot


- **Examples**:

Send text type messages to Dingtalk group

```sh
x dingtalk bot send --text "x-cmd 新版本发布成功"
```

Send markdown type messages to your Dingtalk group

```sh
x dingtalk bot send --markdown --title "A Test" "## x-cmd 新版本发布成功\n v1.0.0"
```

A message with the title "Demo of Dingtalk" will be sent, linking to "https://x-cmd.com/mod/dingtalk"

```sh
x dingtalk bot send --richtext --card "Demo of Dingtalk" "https://x-cmd.com/mod/dingtalk" 'https://www.x-cmd.com/data-image/mod/ps.webp'

```

- **Usage**:

```sh
x dingtalk bot send [OPTIONS] [FLAGS]
```

- **Options**:


| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--raw` |  | send raw json |
| `--text` |  | Send text type messages |
| `--markdown` |  | Send markdown type messages |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--link` | Send link type messages |
| `--richtext` | Send rich text type messages |
| `--sing_action` | Send overall jump ActionCard message |
| `--multi_action` | Send an independently jump ActionCard message |
