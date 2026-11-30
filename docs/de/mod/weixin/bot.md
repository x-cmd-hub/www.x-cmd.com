---
url: /de/mod/weixin/bot.md
---
# x weixin bot

Funktionen des WeChat-Bots

## Beispiele

Textnachricht an den WeChat-Bot senden

```sh
x weixin bot send --text "Hello from WeChat bot"
```

Bild an den WeChat-Bot senden

```sh
x weixin bot send --image /path/to/image.jpg
```

Datei an den WeChat-Bot senden

```sh
x weixin bot send --file /path/to/file.pdf
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x weixin bot send](#x-weixin-bot-send) | Nachrichten an den WeChat-Bot senden |
| [x weixin bot service](#x-weixin-bot-service) | Gateway-Dienst verwalten |
| [x weixin bot data](#x-weixin-bot-data) | Chat-Datensätze des WeChat-Bots abrufen |


### x weixin bot send

Nachrichten an den WeChat-Bot senden


- **Beispiele**:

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

- **Verwendung**:

```sh
x weixin bot send
```

### x weixin bot service

Gateway-Dienst verwalten


- **Beispiele**:

Beispiel: Nachrichtenempfang starten

```sh
x weixin service start
```

Beispiel: Gateway-Dienst beenden

```sh
x weixin service stop
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x weixin bot service start](#x-weixin-bot-service-start) | Gateway-Dienst starten |
| [x weixin bot service stop](#x-weixin-bot-service-stop) | Gateway-Dienst beenden |
| [x weixin bot service restart](#x-weixin-bot-service-restart) | Gateway-Dienst neu starten |
| [x weixin bot service status](#x-weixin-bot-service-status) | Status des Gateway-Dienstes anzeigen und das Gateway prüfen |
| [x weixin bot service log](#x-weixin-bot-service-log) | Protokoll des Gateway-Dienstes anzeigen |


### x weixin bot service start

Gateway-Dienst starten


- **Verwendung**:

```sh
x weixin bot service start
```

### x weixin bot service stop

Gateway-Dienst beenden


- **Verwendung**:

```sh
x weixin bot service stop
```

### x weixin bot service restart

Gateway-Dienst neu starten


- **Verwendung**:

```sh
x weixin bot service restart
```

### x weixin bot service status

Status des Gateway-Dienstes anzeigen und das Gateway prüfen


- **Verwendung**:

```sh
x weixin bot service status
```

### x weixin bot service log

Protokoll des Gateway-Dienstes anzeigen


- **Verwendung**:

```sh
x weixin bot service log
```

### x weixin bot data

Chat-Datensätze des WeChat-Bots abrufen


- **Beispiele**:

Pfad der Datendatei anzeigen

```sh
x weixin bot data which
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x weixin bot data which](#x-weixin-bot-data-which) | Pfad der Datendatei anzeigen |


### x weixin bot data which

Pfad der Datendatei anzeigen


- **Verwendung**:

```sh
x weixin bot data which
```