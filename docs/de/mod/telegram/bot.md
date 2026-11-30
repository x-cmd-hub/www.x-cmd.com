---
url: /de/mod/telegram/bot.md
---
# x telegram bot

Nachrichten mit einem Telegram-Gruppenbot senden

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x telegram bot send](#x-telegram-bot-send) | Nachrichten mit einem Telegram-Gruppenbot senden |
| [x telegram bot service](#x-telegram-bot-service) | Gateway-Service verwalten |
| [x telegram bot data](#x-telegram-bot-data) | Datendateien des Telegram-Bots verwalten |


### x telegram bot send

Nachrichten mit einem Telegram-Gruppenbot senden


- **Beispiele**:

Textnachrichten an die Telegram-Gruppe senden

```sh
x telegram bot send --text "x-cmd v1.0 released successfully"
```

Textnachrichten an den Telegram-Kanal senden

```sh
x telegram bot send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

Textnachricht senden und in der Datendatei speichern

```sh
x telegram bot send --text --chatid "-967810017" --fp "x-cmd v1.0 released successfully"
```

a.png-Bilder an die Telegram-Gruppe senden

```sh
x telegram bot send --image --chatid "-967810017" --file_path ./a.png
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x telegram bot send --text](#x-telegram-bot-send-text) | Eine Textnachricht senden |
| [x telegram bot send --raw](#x-telegram-bot-send-raw) | Roh-JSON senden |
| [x telegram bot send --contact](#x-telegram-bot-send-contact) | Telefonkontakt senden |
| [x telegram bot send --dice](#x-telegram-bot-send-dice) | Ein animiertes Emoji senden, das Zufallswerte anzeigt |
| [x telegram bot send --location](#x-telegram-bot-send-location) | Standort senden |
| [x telegram bot send --venue](#x-telegram-bot-send-venue) | Einen Kartenstandort mit einer Beschreibung des Ortes senden |
| [x telegram bot send --poll](#x-telegram-bot-send-poll) | Eine Umfragenachricht senden |
| [x telegram bot send --stop_poll](#x-telegram-bot-send-stop-poll) | Eine Umfrage beenden |
| [x telegram bot send --image](#x-telegram-bot-send-image) | Eine Bildnachricht senden |
| [x telegram bot send --file](#x-telegram-bot-send-file) | Eine allgemeine Dateinachricht senden |
| [x telegram bot send --video_note](#x-telegram-bot-send-video-note) | Eine Video-Nachricht senden |
| [x telegram bot send --video](#x-telegram-bot-send-video) | Eine Video-Nachricht senden |
| [x telegram bot send --audio](#x-telegram-bot-send-audio) | Eine Audio-Nachricht senden |
| [x telegram bot send --voice](#x-telegram-bot-send-voice) | Eine Sprachnachricht senden |
| [x telegram bot send --animation](#x-telegram-bot-send-animation) | Eine Animationsnachricht senden (GIF oder H.264/MPEG-4 AVC-Video ohne Ton) |


### x telegram bot send --text

Eine Textnachricht senden


- **Beispiele**:

Textnachrichten an die Telegram-Gruppe senden

```sh
x telegram bot send --text "x-cmd v1.0 released successfully"
```

Textnachrichten an die Telegram-Gruppe senden

```sh
x telegram bot send --text --chatid "-967810017" "x-cmd v1.0 released successfully"
```

Textnachrichten an den Telegram-Kanal senden

```sh
x telegram bot send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

Textnachricht senden und in der Datendatei speichern

```sh
x telegram bot send --text --chatid "-967810017" --fp "x-cmd v1.0 released successfully"
```

- **Verwendung**:

```sh
x telegram bot send --text [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Nachrichteninhalt als Markdown-Text |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--chatid` | Eindeutige Kennung des Ziel-Chats oder Benutzername des Zielkanals (im Format @channelusername) |
| `--token` | Das Token, das von den angegebenen Gruppenbots zum Senden von Nachrichten verwendet wird |
| `--pipe`, `-p` | Angeben, um den Inhalt der Pipe zu erhalten |
| `--fp` | Gesendeten Nachrichteninhalt in der Datendatei aufzeichnen |


### x telegram bot send --raw

Roh-JSON senden


- **Beispiele**:

Textnachrichten an die Telegram-Gruppe senden

```sh
x telegram bot send raw - <<A
  {
      "chat_id": "-790401234",
      "text": "hello"
  }
  A
```

- **Verwendung**:

```sh
x telegram bot send --raw [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Der gesendete ursprüngliche JSON-Nachrichteninhalt. Sie können JSON-Daten mit \"-\" von der Standardeingabe lesen |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--msg_type` | Nachrichtentyp angeben |
| `--token` | Das Token, das von den angegebenen Gruppenbots zum Senden von Nachrichten verwendet wird |


### x telegram bot send --contact

Telefonkontakt senden


- **Beispiele**:

Telefonkontakt an die Telegram-Gruppe senden

```sh
x telegram bot send --contact --chatid "-967810017" --phone_number "123456789" --first_name "x-cmd"
```

- **Verwendung**:

```sh
x telegram bot send --contact [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--phone_number` | Telefonnummer des Kontakts |
| `--first_name` | Vorname des Kontakts |
| `--chatid` | Eindeutige Kennung des Ziel-Chats oder Benutzername des Zielkanals (im Format @channelusername) |
| `--token` | Das Token, das von den angegebenen Gruppenbots zum Senden von Nachrichten verwendet wird |
| `--fp` | Gesendeten Nachrichteninhalt in der Datendatei aufzeichnen |


### x telegram bot send --dice

Ein animiertes Emoji senden, das Zufallswerte anzeigt


- **Beispiele**:

Ein animiertes Emoji senden, das Zufallswerte anzeigt

```sh
x telegram bot send --dice --chatid "-967810017"
```

- **Verwendung**:

```sh
x telegram bot send --dice [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--chatid` | Eindeutige Kennung des Ziel-Chats oder Benutzername des Zielkanals (im Format @channelusername) |
| `--token` | Das Token, das von den angegebenen Gruppenbots zum Senden von Nachrichten verwendet wird |
| `--fp` | Gesendeten Nachrichteninhalt in der Datendatei aufzeichnen |


### x telegram bot send --location

Standort senden


- **Beispiele**:

Einen Kartenstandort mit Breitengrad 52 und Längengrad 53 an die Telegram-Gruppe senden

```sh
x telegram bot send --location --chatid "-967810017" --latitude "52" --longitude "53"
```

- **Verwendung**:

```sh
x telegram bot send --location [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--latitude` | Breitengrad des Standorts |
| `--longitude` | Längengrad des Standorts |
| `--chatid` | Eindeutige Kennung des Ziel-Chats oder Benutzername des Zielkanals (im Format @channelusername) |
| `--token` | Das Token, das von den angegebenen Gruppenbots zum Senden von Nachrichten verwendet wird |
| `--fp` | Gesendeten Nachrichteninhalt in der Datendatei aufzeichnen |


### x telegram bot send --venue

Einen Kartenstandort mit einer Beschreibung des Ortes senden


- **Beispiele**:

Standort mit Ortsbeschreibung an die Telegram-Gruppe senden

```sh
x telegram bot send --venue --chatid "-967810017" --title "Starbucks" --address "123 Main Street" --latitude "52" --longitude "53"
```

- **Verwendung**:

```sh
x telegram bot send --venue [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--title` | Name des Ortes |
| `--address` | Adresse des Ortes |
| `--latitude` | Breitengrad des Standorts |
| `--longitude` | Längengrad des Standorts |
| `--chatid` | Eindeutige Kennung des Ziel-Chats oder Benutzername des Zielkanals (im Format @channelusername) |
| `--token` | Das Token, das von den angegebenen Gruppenbots zum Senden von Nachrichten verwendet wird |
| `--fp` | Gesendeten Nachrichteninhalt in der Datendatei aufzeichnen |


### x telegram bot send --poll

Eine Umfragenachricht senden


- **Beispiele**:

Eine Umfrage an eine Telegram-Gruppe senden

```sh
x telegram bot send --poll --chatid "-967810017" --question "A Test" --options test1,test2
```

- **Verwendung**:

```sh
x telegram bot send --poll [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--question` | Frage der Umfrage, 1-300 Zeichen |
| `--options` | Eine Liste von 2-10 Antwortoptionen |
| `--chatid` | Eindeutige Kennung des Ziel-Chats oder Benutzername des Zielkanals (im Format @channelusername) |
| `--token` | Das Token, das von den angegebenen Gruppenbots zum Senden von Nachrichten verwendet wird |
| `--fp` | Gesendeten Nachrichteninhalt in der Datendatei aufzeichnen |


### x telegram bot send --stop_poll

Eine Umfrage beenden


- **Verwendung**:

```sh
x telegram bot send --stop_poll [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--message_id` | Kennung der ursprünglichen Nachricht mit der Umfrage |
| `--chatid` | Eindeutige Kennung des Ziel-Chats oder Benutzername des Zielkanals (im Format @channelusername) |
| `--token` | Das Token, das von den angegebenen Gruppenbots zum Senden von Nachrichten verwendet wird |
| `--fp` | Gesendeten Nachrichteninhalt in der Datendatei aufzeichnen |


### x telegram bot send --image

Eine Bildnachricht senden


- **Beispiele**:

a.png-Bilder an die Telegram-Gruppe senden

```sh
x telegram bot send --image --chatid "-967810017" --file_path ./a.png
```

Bild senden und in der Datendatei speichern

```sh
x telegram bot send --image --chatid "-967810017" --fp --file_path ./a.png
```

- **Verwendung**:

```sh
x telegram bot send --image [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--file_path` | Dateipfad |
| `--chatid` | Eindeutige Kennung des Ziel-Chats oder Benutzername des Zielkanals (im Format @channelusername) |
| `--token` | Das Token, das von den angegebenen Gruppenbots zum Senden von Nachrichten verwendet wird |
| `--fp` | Eine lokale Kopie der Datei speichern und ihren Pfad in der Datendatei aufzeichnen |


### x telegram bot send --file

Eine allgemeine Dateinachricht senden


- **Beispiele**:

a.txt-Datei an die Telegram-Gruppe senden

```sh
x telegram bot send --file --chatid "-967810017" --file_path ./a.txt
```

Datei senden und in der Datendatei speichern

```sh
x telegram bot send --file --chatid "-967810017" --fp --file_path ./a.txt
```

- **Verwendung**:

```sh
x telegram bot send --file [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--file_path` | Dateipfad |
| `--chatid` | Eindeutige Kennung des Ziel-Chats oder Benutzername des Zielkanals (im Format @channelusername) |
| `--token` | Das Token, das von den angegebenen Gruppenbots zum Senden von Nachrichten verwendet wird |
| `--fp` | Eine lokale Kopie der Datei speichern und ihren Pfad in der Datendatei aufzeichnen |


### x telegram bot send --video_note

Eine Video-Nachricht senden


- **Beispiele**:

a.mp4-Videonotiz an die Telegram-Gruppe senden

```sh
x telegram bot send --video_note --chatid "-967810017" --file_path ./a.mp4
```

Video-Nachricht senden und in der Datendatei speichern

```sh
x telegram bot send --video_note --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Verwendung**:

```sh
x telegram bot send --video_note [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--file_path` | Dateipfad |
| `--chatid` | Eindeutige Kennung des Ziel-Chats oder Benutzername des Zielkanals (im Format @channelusername) |
| `--token` | Das Token, das von den angegebenen Gruppenbots zum Senden von Nachrichten verwendet wird |
| `--fp` | Eine lokale Kopie der Datei speichern und ihren Pfad in der Datendatei aufzeichnen |


### x telegram bot send --video

Eine Video-Nachricht senden


- **Beispiele**:

a.mp4-Video an die Telegram-Gruppe senden

```sh
x telegram bot send --video --chatid "-967810017" --file_path ./a.mp4
```

Video senden und in der Datendatei speichern

```sh
x telegram bot send --video --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Verwendung**:

```sh
x telegram bot send --video [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--file_path` | Dateipfad |
| `--chatid` | Eindeutige Kennung des Ziel-Chats oder Benutzername des Zielkanals (im Format @channelusername) |
| `--token` | Das Token, das von den angegebenen Gruppenbots zum Senden von Nachrichten verwendet wird |
| `--fp` | Eine lokale Kopie der Datei speichern und ihren Pfad in der Datendatei aufzeichnen |


### x telegram bot send --audio

Eine Audio-Nachricht senden


- **Beispiele**:

a.mp4-Audio an die Telegram-Gruppe senden

```sh
x telegram bot send --audio --chatid "-967810017" --file_path ./a.mp4
```

Audio senden und in der Datendatei speichern

```sh
x telegram bot send --audio --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Verwendung**:

```sh
x telegram bot send --audio [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--file_path` | Dateipfad |
| `--chatid` | Eindeutige Kennung des Ziel-Chats oder Benutzername des Zielkanals (im Format @channelusername) |
| `--token` | Das Token, das von den angegebenen Gruppenbots zum Senden von Nachrichten verwendet wird |
| `--fp` | Eine lokale Kopie der Datei speichern und ihren Pfad in der Datendatei aufzeichnen |


### x telegram bot send --voice

Eine Sprachnachricht senden


- **Beispiele**:

a.mp4-Sprachnachricht an die Telegram-Gruppe senden

```sh
x telegram bot send voice --chatid "-967810017" --file_path ./a.mp4
```

Sprachnachricht senden und in der Datendatei speichern

```sh
x telegram bot send --voice --chatid "-967810017" --fp --file_path ./a.mp4
```

- **Verwendung**:

```sh
x telegram bot send --voice [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--file_path` | Dateipfad |
| `--chatid` | Eindeutige Kennung des Ziel-Chats oder Benutzername des Zielkanals (im Format @channelusername) |
| `--token` | Das Token, das von den angegebenen Gruppenbots zum Senden von Nachrichten verwendet wird |
| `--fp` | Eine lokale Kopie der Datei speichern und ihren Pfad in der Datendatei aufzeichnen |


### x telegram bot send --animation

Eine Animationsnachricht senden (GIF oder H.264/MPEG-4 AVC-Video ohne Ton)


- **Beispiele**:

a.gif-Animationsdatei an die Telegram-Gruppe senden

```sh
x telegram bot send --animation --chatid "-967810017" --file_path ./a.gif
```

Animation senden und in der Datendatei speichern

```sh
x telegram bot send --animation --chatid "-967810017" --fp --file_path ./a.gif
```

- **Verwendung**:

```sh
x telegram bot send --animation [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--file_path` | Dateipfad |
| `--chatid` | Eindeutige Kennung des Ziel-Chats oder Benutzername des Zielkanals (im Format @channelusername) |
| `--token` | Das Token, das von den angegebenen Gruppenbots zum Senden von Nachrichten verwendet wird |
| `--fp` | Eine lokale Kopie der Datei speichern und ihren Pfad in der Datendatei aufzeichnen |


### x telegram bot service

Gateway-Service verwalten


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x telegram bot service start](#x-telegram-bot-service-start) | Gateway-Service starten |
| [x telegram bot service stop](#x-telegram-bot-service-stop) | Gateway-Service beenden |
| [x telegram bot service status](#x-telegram-bot-service-status) | Status des Gateway-Service anzeigen + Gateway prüfen |
| [x telegram bot service log](#x-telegram-bot-service-log) | Gateway-Service-Protokoll anzeigen |


### x telegram bot service start

Gateway-Service starten


- **Verwendung**:

```sh
x telegram bot service start
```

### x telegram bot service stop

Gateway-Service beenden


- **Verwendung**:

```sh
x telegram bot service stop
```

### x telegram bot service status

Status des Gateway-Service anzeigen + Gateway prüfen


- **Verwendung**:

```sh
x telegram bot service status
```

### x telegram bot service log

Gateway-Service-Protokoll anzeigen


- **Verwendung**:

```sh
x telegram bot service log
```

### x telegram bot data

Datendateien des Telegram-Bots verwalten


- **Beispiele**:

Pfad der Datendatei für den angegebenen Chat anzeigen

```sh
x telegram bot data which <chat_id>
```

Gesendete Nachrichtenprotokolle ausgeben

```sh
x telegram bot data get <chat_id>
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x telegram bot data get](#x-telegram-bot-data-get) | Gesendete Nachrichtenprotokolle ausgeben |


### x telegram bot data get

Gesendete Nachrichtenprotokolle ausgeben


- **Beispiele**:

Gesendete Nachrichtenprotokolle für den angegebenen Chat ausgeben

```sh
x telegram bot data get <chat_id>
```

- **Verwendung**:

```sh
x telegram bot data get <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Chat-ID |
