---
url: /de/mod/qywx/abot.md
---
# x qywx abot

Nachrichten senden und den Listener-Dienst mit dem WXwork intelligenten Bot verwalten

## Beispiele

Textnachrichten mit dem intelligenten Bot senden

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

Listener-Dienst des intelligenten Bots starten

```sh
x qywx abot service start
```

Pfad der Datendatei für den angegebenen Chat anzeigen

```sh
x qywx abot data which <chat_id>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x qywx abot send](#x-qywx-abot-send) | Nachrichten mit dem WXwork intelligenten Bot senden |
| [x qywx abot service](#x-qywx-abot-service) | Listener-Dienst des intelligenten Bots verwalten |
| [x qywx abot data](#x-qywx-abot-data) | Datendateien des intelligenten Bots verwalten |


### x qywx abot send

Nachrichten mit dem WXwork intelligenten Bot senden


- **Beispiele**:

Textnachricht an den angegebenen Chat senden

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

Bildnachricht an den angegebenen Chat senden

```sh
x qywx abot send --image --chatid <chat_id> /path/to/image.png
```

Datei an den angegebenen Chat senden

```sh
x qywx abot send --file --chatid <chat_id> /path/to/file.pdf
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x qywx abot send --text](#x-qywx-abot-send-text) | Textnachrichten senden |
| [x qywx abot send --image](#x-qywx-abot-send-image) | Bildnachrichten senden |
| [x qywx abot send --file](#x-qywx-abot-send-file) | Dateien senden |


### x qywx abot send --text

Textnachrichten senden


- **Verwendung**:

```sh
x qywx abot send --text [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | Chat-ID |
| `--chat_type` 0&#124;1&#124;2 | Chat-Typ. 1: privat; 2: Gruppe; 0 oder leer: kompatibel |


### x qywx abot send --image

Bildnachrichten senden


- **Verwendung**:

```sh
x qywx abot send --image [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | Chat-ID |
| `--chat_type` 0&#124;1&#124;2 | Chat-Typ. 1: privat; 2: Gruppe; 0 oder leer: kompatibel |


### x qywx abot send --file

Dateien senden


- **Verwendung**:

```sh
x qywx abot send --file [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--chatid` &lt;chatid&gt; | Chat-ID |
| `--chat_type` 0&#124;1&#124;2 | Chat-Typ. 1: privat; 2: Gruppe; 0 oder leer: kompatibel |


### x qywx abot service

Listener-Dienst des intelligenten Bots verwalten


- **Beispiele**:

Listener-Dienst starten

```sh
x qywx abot service start
```

Listener-Dienst stoppen

```sh
x qywx abot service stop
```

Dienststatus prüfen

```sh
x qywx abot service status
```

Dienstprotokolle anzeigen

```sh
x qywx abot service log <chat_id>
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x qywx abot service start](#x-qywx-abot-service-start) | Listener-Dienst des intelligenten Bots starten |
| [x qywx abot service stop](#x-qywx-abot-service-stop) | Listener-Dienst des intelligenten Bots stoppen |
| [x qywx abot service restart](#x-qywx-abot-service-restart) | Listener-Dienst des intelligenten Bots neu starten |
| [x qywx abot service status](#x-qywx-abot-service-status) | Status des Listener-Dienstes des intelligenten Bots anzeigen |
| [x qywx abot service log](#x-qywx-abot-service-log) | Protokolle des Listener-Dienstes des intelligenten Bots anzeigen |


### x qywx abot service start

Listener-Dienst des intelligenten Bots starten


- **Verwendung**:

```sh
x qywx abot service start
```

### x qywx abot service stop

Listener-Dienst des intelligenten Bots stoppen


- **Verwendung**:

```sh
x qywx abot service stop
```

### x qywx abot service restart

Listener-Dienst des intelligenten Bots neu starten


- **Verwendung**:

```sh
x qywx abot service restart
```

### x qywx abot service status

Status des Listener-Dienstes des intelligenten Bots anzeigen


- **Verwendung**:

```sh
x qywx abot service status
```

### x qywx abot service log

Protokolle des Listener-Dienstes des intelligenten Bots anzeigen


- **Verwendung**:

```sh
x qywx abot service log
```

### x qywx abot data

Datendateien des intelligenten Bots verwalten


- **Beispiele**:

Pfad der Datendatei für den angegebenen Chat anzeigen

```sh
x qywx abot data which <chat_id>
```

- **Verwendung**:

```sh
x qywx abot data
```