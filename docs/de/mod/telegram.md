---
url: /de/mod/telegram.md
---
# x telegram

Mit `x telegram` Nachrichten an Ihre Telegram-Gruppe oder Ihren Kanal senden. Für die erste Verwendung muss das Bot-Token konfiguriert werden.


::: tip Gruppenbot (x telegram bot)
Anwendungsfall: Einseitige Benachrichtigungen an Gruppen/Kanäle, z. B. CI/CD-Build-Benachrichtigungen, Serverüberwachungswarnungen

Für die Ersteinrichtung wird ein Bot-Token benötigt

Konfigurationsbefehl: x telegram --cfg token=&lt;token&gt;

Einrichtungsanleitung: https://core.telegram.org/bots#how-do-i-create-a-bot
:::

::: tip Integrieren Sie x claw als privaten KI-Assistenten:
1. Bot-Token konfigurieren
2. Telegram-Gateway-Service starten: x telegram bot service start
3. x claw mit Telegram starten: x claw start --telegram
:::


## Beispiele

Konfiguration im interaktiven Modus initialisieren

```sh
x telegram init
```

Token des Gruppenbots festlegen

```sh
x telegram --cfg token=<token>
```

Textnachrichten an die Telegram-Gruppe senden

```sh
x telegram send --text "x-cmd v1.0 released successfully"
```

Textnachrichten an den Telegram-Kanal senden

```sh
x telegram send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

a.png-Bilder an die Telegram-Gruppe senden

```sh
x telegram send --image --chatid "-967810017" --file_path ./a.png
```

Telegram-Gateway-Service starten

```sh
x telegram bot service start
```

Status des Gateway-Service anzeigen

```sh
x telegram bot service status
```

Gateway-Service-Protokoll anzeigen

```sh
x telegram bot service log
```

Gateway-Service beenden

```sh
x telegram bot service stop
```

## Verwendung

```sh
x telegram [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--cfg` |  | Konfiguration für Telegram verwalten |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--cur` | Verwaltung der Standardwerte der aktuellen Sitzung |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x telegram send](/de/mod/telegram/send.md) | Nachrichten mit einem Telegram-Gruppenbot senden (entspricht `x telegram bot send`) |
| [x telegram bot](/de/mod/telegram/bot.md) | Nachrichten mit einem Telegram-Gruppenbot senden |
| [x telegram listen](/de/mod/telegram/listen.md) | Lang-Abfrage für Telegram-Nachrichten |
| [x telegram parse](/de/mod/telegram/parse.md) | Telegram-Nachrichten parsen, Mediendateien automatisch herunterladen |
| [x telegram init](/de/mod/telegram/init.md) | Konfiguration im interaktiven Modus initialisieren |
| [x telegram react](/de/mod/telegram/react.md) | Auf Telegram-Nachrichten lauschen und automatisch im angegebenen Modus antworten |
