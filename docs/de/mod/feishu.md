---
url: /de/mod/feishu.md
---
# x feishu

Feishu-Nachrichten mit x feishu senden.


::: tip Webhook-Bot (x feishu bot)
Anwendungsfall: Einseitige Benachrichtigungen an Gruppen, z. B. CI/CD-Build-Benachrichtigungen (GitHub Actions), Serverüberwachungswarnungen

Einrichtung: https://x-cmd.com/mod/feishu/cookbook-1
:::

::: tip Intelligenter Bot (x feishu abot)
Anwendungsfall: Nachrichten über einen Hintergrund-Listenerdienst senden und empfangen, z. B. Integration mit x claw als privater KI-Assistent

Ersteinrichtung erfordert app_id und app_secret (aus der Erstellung einer Anwendung auf der Feishu Open Platform)

Konfigurationsbefehl: x feishu --cfg app_id=&lt;id&gt; app_secret=&lt;secret&gt;

Einrichtungsanleitung: https://open.feishu.cn/document/develop-an-echo-bot/introduction
:::

::: tip Es gibt zwei Überwachungsmodi:
1. --admin — Privatchatmodus (Standard),

   überwacht Privatchats zwischen dem Bot-Ersteller und dem Bot

   Beim ersten Start muss die owner chat_id konfiguriert werden

   Konfigurationsbefehl: x feishu --cfg chatid=&lt;chat_id&gt;
2. --group — Gruppenchatmodus

   Ohne chat_id: ruft automatisch die gesamte Gruppenliste ab und überwacht jede Gruppe

   Mit chat_id: überwacht die angegebene Gruppe
:::

::: tip
So erhalten Sie die chat_id: Seite -&gt; Einstellungen oben rechts -&gt; Unten finden
:::

::: tip Feishu intelligenten Bot als privaten KI-Assistenten in claw integrieren:
1. app_id, app_secret und owner chat_id konfigurieren
2. Feishu-Hintergrund-Listenerdienst starten: x feishu abot service start
3. x claw starten, um sich mit Feishu zu verbinden: x claw start --feishu
:::


## Beispiele

Konfiguration im interaktiven Modus initialisieren

```sh
x feishu init
```

Texttyp-Nachrichten an die Feishu-Gruppe senden

```sh
x feishu send --text "x-cmd 新版本发布成功"
```

Textnachrichten mit dem intelligenten Bot senden

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

Intelligenten Bot-Listener-Dienst starten (privater Chat-Modus)

```sh
x feishu abot service start
```

Im Gruppenchat-Modus starten und alle Gruppen abhören

```sh
x feishu abot service start --group
```

Im Gruppenchat-Modus starten und Nachrichten der angegebenen Gruppe abhören

```sh
x feishu abot service start --group <chat_id>
```

Listener-Dienst beenden (privater Chat-Modus)

```sh
x feishu abot service stop
```

Listener-Dienst im Gruppenchat-Modus beenden

```sh
x feishu abot service stop --group
```

Listener-Dienst neu starten (privater Chat-Modus)

```sh
x feishu abot service restart
```

Status des Listener-Dienstes prüfen (privater Chat-Modus)

```sh
x feishu abot service status
```

Serviceprotokolle für den angegebenen Chat anzeigen

```sh
x feishu abot service log <chat_id>
```

Interaktiven REPL-Modus starten, Nachrichten als Befehle ausführen und die Ausgabe zurückgeben

```sh
x feishu react --runner repl
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x feishu send](/de/mod/feishu/send.md) | Nachrichten mit dem Feishu-Gruppenbot (Webhook) senden (entspricht `x feishu bot send`) |
| [x feishu bot](/de/mod/feishu/bot.md) | Nachrichten mit dem Feishu-Gruppenbot (Webhook) senden |
| [x feishu abot](/de/mod/feishu/abot.md) | Nachrichten senden und den Listener-Dienst mit dem Feishu intelligenten Bot verwalten |
| [x feishu listen](/de/mod/feishu/listen.md) | Long-Polling-Listener für Feishu-Nachrichten |
| [x feishu group](/de/mod/feishu/group.md) | Feishu-Gruppen auflisten, Gruppeninformationen und Mitglieder abrufen |
| [x feishu parse](/de/mod/feishu/parse.md) | Feishu-Nachrichten parsen, Mediendateien werden automatisch heruntergeladen |
| [x feishu react](/de/mod/feishu/react.md) | Auf Feishu-Nachrichten lauschen und je nach angegebenem Modus automatisch antworten |
| [x feishu init](/de/mod/feishu/init.md) | Konfiguration im interaktiven Modus initialisieren |
| [x feishu login](/de/mod/feishu/login.md) | Anmeldung, um per QR-Code-Scan einen Feishu-Bot zu erstellen |
| [x feishu --cur](/de/mod/feishu/--cur.md) | Verwaltung der Standardwerte der aktuellen Sitzung |
| [x feishu --cfg](/de/mod/feishu/--cfg.md) | Feishu-Konfiguration verwalten |
