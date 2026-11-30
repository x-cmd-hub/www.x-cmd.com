---
url: /de/mod/claw/feishu.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> feishu

Werkzeuge zur Abfrage von Feishu-Nachrichten

## Beispiele

Szenario: Eine Textnachricht an den Feishu-Chat mit der Chat-ID mychatid senden

```sh
x claw feishu send --chatid mychatid --text 'hello'
```

Szenario: Nachrichten der Zeilen 100-200 für die Chat-ID mychatid gesammelt durchsehen

```sh
x claw feishu get-msg mychatid 100:200
```

Szenario: Nach der Verarbeitung von 100 Nachrichten den Lese-Offset für diese Chat-ID aktualisieren

```sh
x claw feishu update-offset mychatid 100
```

Szenario: Ungelesen-Anzahl für die Chat-ID abrufen, um zu entscheiden, ob ein Agent gestartet wird

```sh
x claw feishu unread-count mychatid
```

Szenario: Bedingtes Lesen — Nachrichten nur abrufen, wenn ungelesene erkannt werden (has-unread nutzt Exit-Code 0/1)

```sh
if x claw feishu has-unread mychatid; then
    x claw feishu recent-msg mychatid
fi

```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x claw feishu get-msg](#x-claw-feishu-get-msg) | Nachrichten nach Zeilenbereich abrufen |
| [x claw feishu unread-count](#x-claw-feishu-unread-count) | Anzahl der ungelesenen Nachrichten anzeigen (gibt die Zahl auf stdout aus) |
| [x claw feishu recent-msg](#x-claw-feishu-recent-msg) | Alle zuletzt eingegangenen ungelesenen Nachrichten anzeigen |
| [x claw feishu has-unread](#x-claw-feishu-has-unread) | Prüfen, ob es ungelesene Nachrichten gibt. Exit-Code 0 bedeutet ja, 1 bedeutet nein. Keine Ausgabe auf stdout; den Exit-Code in Skripten mit if oder &&/&#124;&#124; auswerten. |
| [x claw feishu send](#x-claw-feishu-send) | Text-/Bild-/Dateinachrichten senden |
| [x claw feishu update-offset](#x-claw-feishu-update-offset) | Den Lese-Offset auf die angegebene Zeilennummer setzen und Nachrichten bis zu dieser Zeile als gelesen markieren |


### x claw feishu get-msg

Nachrichten nach Zeilenbereich abrufen


- **Verwendung**:

```sh
x claw feishu get-msg <#1> <#2> <#3>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Feishu chatid |
| `#2` | Zeilenbereich (z. B. 100:200) oder Startzeile |
| `#3` | Endzeilennummer (optional, zusammen mit der Startzeile) |


### x claw feishu unread-count

Anzahl der ungelesenen Nachrichten anzeigen (gibt die Zahl auf stdout aus)


- **Verwendung**:

```sh
x claw feishu unread-count <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Feishu chatid |


### x claw feishu recent-msg

Alle zuletzt eingegangenen ungelesenen Nachrichten anzeigen


- **Verwendung**:

```sh
x claw feishu recent-msg <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Feishu chatid |


### x claw feishu has-unread

Prüfen, ob es ungelesene Nachrichten gibt. Exit-Code 0 bedeutet ja, 1 bedeutet nein. Keine Ausgabe auf stdout; den Exit-Code in Skripten mit if oder &&/&#124;&#124; auswerten.


- **Beispiele**:

Szenario: Abfragen und nur bei Ungelesenen lesen, um leere Durchläufe zu vermeiden

```sh
if x claw feishu has-unread mychatid; then
    x claw feishu recent-msg mychatid
fi

```

- **Verwendung**:

```sh
x claw feishu has-unread <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Feishu chatid |


### x claw feishu send

Text-/Bild-/Dateinachrichten senden


- **Beispiele**:

Eine Textnachricht an den angegebenen Chat senden

```sh
x claw feishu send --chatid <chatid> --text "Hello"
```

Eine Bildnachricht an den angegebenen Chat senden

```sh
x claw feishu send --chatid <chatid> --image /path/to/image.png
```

Eine Datei an den angegebenen Chat senden

```sh
x claw feishu send --chatid <chatid> --file /path/to/file.pdf
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x claw feishu send --text](#x-claw-feishu-send-text) | Eine Textnachricht an den angegebenen Chat senden |
| [x claw feishu send --image](#x-claw-feishu-send-image) | Eine Bildnachricht an den angegebenen Chat senden |
| [x claw feishu send --file](#x-claw-feishu-send-file) | Eine Datei an den angegebenen Chat senden |


### x claw feishu send --text

Eine Textnachricht an den angegebenen Chat senden


- **Beispiele**:

Eine Textnachricht an den angegebenen Chat senden

```sh
x claw feishu send --chatid <chatid> --text "Hello"
```

- **Verwendung**:

```sh
x claw feishu send --text [OPTIONS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Inhalt der Textnachricht |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Feishu chatid |


### x claw feishu send --image

Eine Bildnachricht an den angegebenen Chat senden


- **Beispiele**:

Eine Bildnachricht an den angegebenen Chat senden

```sh
x claw feishu send --chatid <chatid> --image /path/to/image.png
```

- **Verwendung**:

```sh
x claw feishu send --image [OPTIONS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad zur Bilddatei |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Feishu chatid |


### x claw feishu send --file

Eine Datei an den angegebenen Chat senden


- **Beispiele**:

Eine Datei an den angegebenen Chat senden

```sh
x claw feishu send --chatid <chatid> --file /path/to/file.pdf
```

- **Verwendung**:

```sh
x claw feishu send --file [OPTIONS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad zur Datei |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Feishu chatid |


### x claw feishu update-offset

Den Lese-Offset auf die angegebene Zeilennummer setzen und Nachrichten bis zu dieser Zeile als gelesen markieren


- **Beispiele**:

Szenario: Die ersten 100 Nachrichten der Chat-ID als gelesen markieren; beim nächsten Mal ab 101 beginnen

```sh
x claw feishu update-offset mychatid 100
```

- **Verwendung**:

```sh
x claw feishu update-offset <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Feishu chatid |
| `#2` | Die Zeilennummer, auf die der Offset aktualisiert werden soll |
