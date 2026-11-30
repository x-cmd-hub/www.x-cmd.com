---
url: /de/mod/dingtalk/bot.md
---
# x dingtalk bot

Senden Sie Nachrichten mit einem Dingtalk-Gruppenbot

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x dingtalk bot send](#x-dingtalk-bot-send) | Senden Sie Nachrichten mit einem Dingtalk-Gruppenbot |


### x dingtalk bot send

Senden Sie Nachrichten mit einem Dingtalk-Gruppenbot


- **Beispiele**:

Senden Sie Textnachrichten an die Dingtalk-Gruppe

```sh
x dingtalk bot send --text "x-cmd 新版本发布成功"
```

Senden Sie Markdown-Nachrichten an Ihre Dingtalk-Gruppe

```sh
x dingtalk bot send --markdown --title "A Test" "## x-cmd 新版本发布成功\n v1.0.0"
```

Eine Nachricht mit dem Titel "Demo of Dingtalk" wird gesendet und verlinkt auf "https://x-cmd.com/mod/dingtalk"

```sh
x dingtalk bot send --richtext --card "Demo of Dingtalk" "https://x-cmd.com/mod/dingtalk" 'https://www.x-cmd.com/data-image/mod/ps.webp'

```

- **Verwendung**:

```sh
x dingtalk bot send [OPTIONS] [FLAGS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--raw` |  | Roh-JSON senden |
| `--text` |  | Senden Sie Textnachrichten |
| `--markdown` |  | Senden Sie Markdown-Nachrichten |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--link` | Senden Sie Link-Nachrichten |
| `--richtext` | Senden Sie Rich-Text-Nachrichten |
| `--sing_action` | Senden Sie eine ActionCard-Nachricht mit的整体 Sprung |
| `--multi_action` | Senden Sie eine ActionCard-Nachricht mit unabhängigem Sprung |
