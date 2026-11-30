---
url: /de/mod/qywx.md
---
# x qywx

Mit x qywx Nachrichten über WXwork senden und empfangen.


::: tip Webhook-Bot (x qywx bot)
Verwendung: Einseitige Benachrichtigungen an Gruppen, z. B. CI/CD-Build-Benachrichtigungen (GitHub Actions), Serverüberwachungswarnungen

Einrichtung: https://x-cmd.com/mod/qywx/cookbook-1
:::

::: tip Intelligenter Bot (x qywx abot)
Verwendung: Nachrichten über einen WebSocket-Hintergrund-Listener-Dienst senden und empfangen

Für die Ersteinrichtung werden bot_id und bot_secret benötigt (aus der Erstellung einer Anwendung auf der WXwork Open Platform)

Konfigurationsbefehl: x qywx --cfg bot_id=&lt;id&gt; bot_secret=&lt;secret&gt;
:::

::: tip Integrieren mit claw als privaten KI-Assistenten:
1. bot_id und bot_secret konfigurieren
2. WXwork-Hintergrund-Listener-Dienst starten: x qywx abot service start
3. x claw starten, um es mit WXwork zu integrieren: x claw start --qywx
:::


## Beispiele

Konfiguration im interaktiven Modus initialisieren

```sh
x qywx init
```

Textnachrichten an eine WXwork-Gruppe senden

```sh
x qywx send --text "x-cmd 新版本发布成功"
```

Textnachrichten mit dem intelligenten Bot senden

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

Listener-Dienst des intelligenten Bots starten

```sh
x qywx abot service start
```

Listener-Dienst stoppen

```sh
x qywx abot service stop
```

Interaktiven REPL-Modus starten, Nachrichten als Befehle ausführen und Ausgabe zurückgeben

```sh
x qywx react --runner repl
```

## Verwendung

```sh
x qywx [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--cfg` |  | Konfiguration für Qywx verwalten |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--cur` | Verwaltung der Standardwerte der aktuellen Sitzung |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x qywx send](/de/mod/qywx/send.md) | Nachrichten mit dem WXwork-Gruppenbot senden (entspricht `x qywx bot send`) |
| [x qywx bot](/de/mod/qywx/bot.md) | Nachrichten mit dem WXwork-Gruppenbot senden |
| [x qywx abot](/de/mod/qywx/abot.md) | Nachrichten senden und den Listener-Dienst mit dem WXwork intelligenten Bot verwalten |
| [x qywx react](/de/mod/qywx/react.md) | Auf WXwork-Nachrichten lauschen und automatisch gemäß dem angegebenen Modus antworten |
| [x qywx listen](/de/mod/qywx/listen.md) | Auf WXwork-Nachrichten über eine WebSocket-Langverbindung lauschen |
| [x qywx init](/de/mod/qywx/init.md) | Konfiguration im interaktiven Modus initialisieren |
