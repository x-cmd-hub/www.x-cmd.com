---
url: /de/mod/claw/telegram.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> telegram

Werkzeuge zur Abfrage von Telegram-Nachrichten

## Beispiele

Szenario: Eine Textnachricht an den Telegram-Chat mit der Chat-ID mychatid senden

```sh
x claw telegram send --chatid mychatid --text 'hello'
```

Szenario: Nachrichten der Zeilen 100-200 für die Chat-ID mychatid gesammelt durchsehen

```sh
x claw telegram get-msg mychatid 100:200
```

Szenario: Nach der Verarbeitung von 100 Nachrichten den Lese-Offset für diese Chat-ID aktualisieren

```sh
x claw telegram update-offset mychatid 100
```

Szenario: Ungelesen-Anzahl für die Chat-ID abrufen, um zu entscheiden, ob ein Agent gestartet wird

```sh
x claw telegram unread-count mychatid
```

Szenario: Bedingtes Lesen — Nachrichten nur abrufen, wenn ungelesene Nachrichten erkannt wurden (has-unread nutzt Exit-Code 0/1)

```sh
if x claw telegram has-unread mychatid; then
    x claw telegram recent-msg mychatid
fi

```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x claw telegram get-msg](#x-claw-telegram-get-msg) | Nachrichten nach Zeilenbereich abrufen |
| [x claw telegram unread-count](#x-claw-telegram-unread-count) | Anzahl ungelesener Nachrichten anzeigen (gibt die Zahl auf stdout aus) |
| [x claw telegram recent-msg](#x-claw-telegram-recent-msg) | Alle zuletzt eingegangenen ungelesenen Nachrichten anzeigen |
| [x claw telegram has-unread](#x-claw-telegram-has-unread) | Prüfen, ob ungelesene Nachrichten vorhanden sind. Exit-Code 0 bedeutet ja, 1 bedeutet nein. Keine Ausgabe auf stdout; verbrauche den Exit-Code in Skripten mit if oder &&/&#124;&#124;. |
| [x claw telegram send](#x-claw-telegram-send) | Text-/Bild-/Datei-/Vidonachrichten senden |
| [x claw telegram update-offset](#x-claw-telegram-update-offset) | Lese-Offset auf die angegebene Zeilennummer setzen und Nachrichten bis zu dieser Zeile als gelesen markieren |


### x claw telegram get-msg

Nachrichten nach Zeilenbereich abrufen


- **Verwendung**:

```sh
x claw telegram get-msg <#1> <#2> <#3>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Telegram-Chat-ID |
| `#2` | Zeilenbereich (z. B. 100:200) oder Startzeile |
| `#3` | Endzeilennummer (optional, zusammen mit der Startzeile verwendet) |


### x claw telegram unread-count

Anzahl ungelesener Nachrichten anzeigen (gibt die Zahl auf stdout aus)


- **Verwendung**:

```sh
x claw telegram unread-count <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Telegram-Chat-ID |


### x claw telegram recent-msg

Alle zuletzt eingegangenen ungelesenen Nachrichten anzeigen


- **Verwendung**:

```sh
x claw telegram recent-msg <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Telegram-Chat-ID |


### x claw telegram has-unread

Prüfen, ob ungelesene Nachrichten vorhanden sind. Exit-Code 0 bedeutet ja, 1 bedeutet nein. Keine Ausgabe auf stdout; verbrauche den Exit-Code in Skripten mit if oder &&/&#124;&#124;.


- **Beispiele**:

Szenario: Abfragen und nur bei ungelesenen Nachrichten lesen, um leere Durchläufe zu vermeiden

```sh
if x claw telegram has-unread mychatid; then
    x claw telegram recent-msg mychatid
fi

```

- **Verwendung**:

```sh
x claw telegram has-unread <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Telegram-Chat-ID |


### x claw telegram send

Text-/Bild-/Datei-/Vidonachrichten senden


- **Beispiele**:

Eine Textnachricht an den angegebenen Chat senden

```sh
x claw telegram send --chatid <chatid> --text "Hello"
```

Eine Bildnachricht an den angegebenen Chat senden

```sh
x claw telegram send --chatid <chatid> --image /path/to/image.png
```

Eine Datei an den angegebenen Chat senden

```sh
x claw telegram send --chatid <chatid> --file /path/to/file.pdf
```

Eine Videonachricht an den angegebenen Chat senden

```sh
x claw telegram send --chatid <chatid> --video /path/to/video.mp4
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x claw telegram send --text](#x-claw-telegram-send-text) | Eine Textnachricht an den angegebenen Chat senden |
| [x claw telegram send --image](#x-claw-telegram-send-image) | Eine Bildnachricht an den angegebenen Chat senden |
| [x claw telegram send --file](#x-claw-telegram-send-file) | Eine Datei an den angegebenen Chat senden |
| [x claw telegram send --video](#x-claw-telegram-send-video) | Eine Videonachricht an den angegebenen Chat senden |


### x claw telegram send --text

Eine Textnachricht an den angegebenen Chat senden


- **Beispiele**:

Eine Textnachricht an den angegebenen Chat senden

```sh
x claw telegram send --chatid <chatid> --text "Hello"
```

- **Verwendung**:

```sh
x claw telegram send --text [OPTIONS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Inhalt der Textnachricht |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Telegram-Chat-ID |


### x claw telegram send --image

Eine Bildnachricht an den angegebenen Chat senden


- **Beispiele**:

Eine Bildnachricht an den angegebenen Chat senden

```sh
x claw telegram send --chatid <chatid> --image /path/to/image.png
```

- **Verwendung**:

```sh
x claw telegram send --image [OPTIONS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad zur Bilddatei |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Telegram-Chat-ID |


### x claw telegram send --file

Eine Datei an den angegebenen Chat senden


- **Beispiele**:

Eine Datei an den angegebenen Chat senden

```sh
x claw telegram send --chatid <chatid> --file /path/to/file.pdf
```

- **Verwendung**:

```sh
x claw telegram send --file [OPTIONS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad zur Datei |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Telegram-Chat-ID |


### x claw telegram send --video

Eine Videonachricht an den angegebenen Chat senden


- **Beispiele**:

Eine Videonachricht an den angegebenen Chat senden

```sh
x claw telegram send --chatid <chatid> --video /path/to/video.mp4
```

- **Verwendung**:

```sh
x claw telegram send --video [OPTIONS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad zur Videodatei |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Telegram-Chat-ID |


### x claw telegram update-offset

Lese-Offset auf die angegebene Zeilennummer setzen und Nachrichten bis zu dieser Zeile als gelesen markieren


- **Beispiele**:

Szenario: Die ersten 100 Nachrichten der Chat-ID als gelesen markieren; beim nächsten Mal ab 101 beginnen

```sh
x claw telegram update-offset mychatid 100
```

- **Verwendung**:

```sh
x claw telegram update-offset <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Telegram-Chat-ID |
| `#2` | Die Zeilennummer, auf die der Offset aktualisiert werden soll |
