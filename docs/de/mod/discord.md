---
url: /de/mod/discord.md
---
# x discord

Verwende x discord, um Nachrichten an deine Discord-Gruppe zu senden. Bei der ersten Verwendung muss die webhook-URL konfiguriert werden.


::: tip Anleitung zum Erhalten der webhook-URL für den Discord-Gruppenbot:  https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks
- Verwenden Sie im interaktiven Modus `x discord init`, um die Konfiguration zu initialisieren. Die Konfiguration wird lokal gespeichert.
- Führen Sie den Befehl `x discord --cfg webhook=<webhook_url>` aus, um die webhook-URL hinzuzufügen.
:::


## Beispiele

Textnachrichten an dein Discord senden

```sh
x discord send <content>
```

## Verwendung

```sh
x discord [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--cfg` |  | Konfiguration für Discord verwalten |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--cur` | Verwaltung der Standardwerte der aktuellen Sitzung |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x discord send](/de/mod/discord/send.md) | Nachrichten senden |
| [x discord bot](/de/mod/discord/bot.md) | Nachrichten senden |
| [x discord init](/de/mod/discord/init.md) | Konfiguration im interaktiven Modus initialisieren |
