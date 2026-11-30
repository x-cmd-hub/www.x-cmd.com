---
url: /de/mod/dingtalk.md
---
# x dingtalk

Verwenden Sie x dingtalk, um Nachrichten an Ihre Dingtalk-Gruppe zu senden. Bei der ersten Verwendung muss die Webhook-URL konfiguriert werden.


::: tip Anleitung zum Abrufen der Webhook-URL für den Dingtalk-Gruppenbot:  https://open.dingtalk.com/document/orgapp/custom-robot-access#title-jfe-yo9-jl2
- Verwenden Sie im interaktiven Modus `x dingtalk init`, um die Konfiguration zu initialisieren. Die Konfiguration wird lokal gespeichert.
- Führen Sie den Befehl `x dingtalk --cfg webhook=<webhook_url>` aus, um die Webhook-URL hinzuzufügen.
:::


## Beispiele

Webhook-URL festlegen

```sh
x dingtalk --cfg webhook=<webhook>
```

Senden Sie Textnachrichten an die Dingtalk-Gruppe

```sh
x dingtalk send --text "x-cmd 新版本发布成功"
```

Senden Sie Markdown-Nachrichten an Ihre Dingtalk-Gruppe

```sh
x dingtalk send --markdown --title "A Test" "## x-cmd 新版本发布成功\n v1.0.0"
```

Eine Nachricht mit dem Titel "Demo of Dingtalk" wird gesendet und verlinkt auf "https://x-cmd.com/mod/dingtalk"

```sh
x dingtalk send --richtext --card "Demo of Dingtalk" "https://x-cmd.com/mod/dingtalk" 'https://www.x-cmd.com/data-image/mod/ps.webp'

```

## Verwendung

```sh
x dingtalk [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--cfg` |  | Dingtalk-Konfiguration verwalten |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--cur` | Verwaltung der Standardwerte der aktuellen Sitzung |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x dingtalk send](/de/mod/dingtalk/send.md) | Senden Sie Nachrichten mit einem Dingtalk-Gruppenbot (entspricht `x dingtalk bot send`) |
| [x dingtalk bot](/de/mod/dingtalk/bot.md) | Senden Sie Nachrichten mit einem Dingtalk-Gruppenbot |
| [x dingtalk init](/de/mod/dingtalk/init.md) | Initialisieren Sie die Konfiguration im interaktiven Modus |
