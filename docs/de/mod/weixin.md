---
url: /de/mod/weixin.md
---
# x weixin

Mit x weixin Nachrichten an den WeChat-clawbot senden. Für die erste Verwendung ist eine Anmeldung per QR-Code erforderlich.


::: tip
- Verwenden Sie in der interaktiven Umgebung `x weixin login`, um sich per QR-Code anzumelden. Die Zugangsdaten werden lokal gespeichert.
- Führen Sie `x weixin --cfg bot_token=<bot_token>` aus, um das Bot-Token direkt zu setzen.
:::


## Beispiele

Beim WeChat-Bot über QR-Code anmelden

```sh
x weixin login
```

Nachrichtenempfang starten

```sh
x weixin listen poll
```

Textnachricht an den WeChat-Bot senden

```sh
x weixin send --text "Hello from WeChat bot"
```

Bild an den WeChat-Bot senden

```sh
x weixin send --image /path/to/image.jpg
```

Datei an den WeChat-Bot senden

```sh
x weixin send --file /path/to/file.pdf
```

Interaktiven REPL-Modus starten, Nachrichten als Befehle ausführen und die Ausgabe zurückgeben

```sh
x weixin react --runner repl
```

Die letzten 10 Nachrichteneinträge auswerten (einschließlich Medien-Download und -Entschlüsselung)

```sh
x weixin parse 1:10
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x weixin bot](/de/mod/weixin/bot.md) | Funktionen des WeChat-Bots |
| [x weixin send](/de/mod/weixin/send.md) | Nachrichten an den WeChat-Bot senden (Kurzform für 'x weixin bot send') |
| [x weixin login](/de/mod/weixin/login.md) | Beim WeChat-Bot über QR-Code anmelden |
| [x weixin listen](/de/mod/weixin/listen.md) | Long-Polling für WeChat-Nachrichten |
| [x weixin parse](/de/mod/weixin/parse.md) | WeChat-Nachrichten auswerten, Mediendateien automatisch herunterladen und entschlüsseln |
| [x weixin react](/de/mod/weixin/react.md) | WeChat-Nachrichten abhören und anhand des angegebenen Modus automatisch antworten |
| [x weixin --cur](/de/mod/weixin/--cur.md) | Verwaltung der Standardwerte der aktuellen Sitzung |
| [x weixin --cfg](/de/mod/weixin/--cfg.md) | WeChat-Konfigurationsverwaltung |
