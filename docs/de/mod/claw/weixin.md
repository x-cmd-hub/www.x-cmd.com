---
url: /de/mod/claw/weixin.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> weixin

Werkzeuge zur Abfrage von WeChat-Nachrichten

## Beispiele

Szenario: Eine Textnachricht an den Weixin-Chat mit der Chat-ID mychatid senden

```sh
x claw weixin send --chatid mychatid --text 'hello'
```

Szenario: Nachrichten der Zeilen 100-200 für die Chat-ID mychatid gesammelt durchsehen

```sh
x claw weixin get-msg mychatid 100:200
```

Szenario: Nach der Verarbeitung von 100 Nachrichten den Lese-Offset für diese Chat-ID aktualisieren

```sh
x claw weixin update-offset mychatid 100
```

Szenario: Ungelesen-Anzahl für die Chat-ID abrufen, um zu entscheiden, ob ein Agent gestartet wird

```sh
x claw weixin unread-count mychatid
```

Szenario: Bedingtes Lesen — Nachrichten nur abrufen, wenn ungelesene Nachrichten erkannt wurden (has-unread nutzt Exit-Code 0/1)

```sh
if x claw weixin has-unread mychatid; then
    x claw weixin recent-msg mychatid
fi

```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x claw weixin send](#x-claw-weixin-send) | Text-/Bild-/Datei-/Vidonachrichten senden. Hinweis: Das zugrunde liegende `x weixin bot send` unterstützt `--chatid` noch nicht, daher werden alle Nachrichten weiterhin von einem einzigen WeChat-Konto gesendet; `--chatid` wird nur von claw verwendet, um gesendete Einträge pro Chat zu trennen. |
| [x claw weixin get-sent](#x-claw-weixin-get-sent) | Gesendete Nachrichtenverläufe für die angegebene Chat-ID abrufen |
| [x claw weixin get-msg](#x-claw-weixin-get-msg) | Nachrichten nach Zeilenbereich abrufen |
| [x claw weixin unread-count](#x-claw-weixin-unread-count) | Anzahl ungelesener Nachrichten anzeigen (gibt die Zahl auf stdout aus) |
| [x claw weixin recent-msg](#x-claw-weixin-recent-msg) | Alle zuletzt eingegangenen ungelesenen Nachrichten anzeigen |
| [x claw weixin has-unread](#x-claw-weixin-has-unread) | Prüfen, ob ungelesene Nachrichten vorhanden sind. Exit-Code 0 bedeutet ja, 1 bedeutet nein. Keine Ausgabe auf stdout; verbrauche den Exit-Code in Skripten mit if oder &&/&#124;&#124;. |
| [x claw weixin update-offset](#x-claw-weixin-update-offset) | Lese-Offset auf die angegebene Zeilennummer setzen und Nachrichten bis zu dieser Zeile als gelesen markieren |


### x claw weixin send

Text-/Bild-/Datei-/Vidonachrichten senden. Hinweis: Das zugrunde liegende `x weixin bot send` unterstützt `--chatid` noch nicht, daher werden alle Nachrichten weiterhin von einem einzigen WeChat-Konto gesendet; `--chatid` wird nur von claw verwendet, um gesendete Einträge pro Chat zu trennen.


- **Beispiele**:

Eine Textnachricht senden (--chatid wird nur von claw zur internen Trennung der Einträge verwendet)

```sh
x claw weixin send --chatid <chatid> --text "Hello"
```

Eine Bildnachricht senden (--chatid wird nur von claw zur internen Trennung der Einträge verwendet)

```sh
x claw weixin send --chatid <chatid> --image /path/to/image.png
```

Eine Dateinachricht senden (--chatid wird nur von claw zur internen Trennung der Einträge verwendet)

```sh
x claw weixin send --chatid <chatid> --file /path/to/file.pdf
```

Eine Videonachricht senden (--chatid wird nur von claw zur internen Trennung der Einträge verwendet)

```sh
x claw weixin send --chatid <chatid> --video /path/to/video.mp4
```

- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x claw weixin send --text](#x-claw-weixin-send-text) | Eine Textnachricht an den angegebenen Chat senden |
| [x claw weixin send --image](#x-claw-weixin-send-image) | Eine Bildnachricht an den angegebenen Chat senden |
| [x claw weixin send --file](#x-claw-weixin-send-file) | Eine Datei an den angegebenen Chat senden |
| [x claw weixin send --video](#x-claw-weixin-send-video) | Eine Videonachricht an den angegebenen Chat senden |


### x claw weixin send --text

Eine Textnachricht an den angegebenen Chat senden


- **Beispiele**:

Eine Textnachricht an den angegebenen Chat senden

```sh
x claw weixin send --chatid <chatid> --text "Hello"
```

- **Verwendung**:

```sh
x claw weixin send --text [OPTIONS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Inhalt der Textnachricht |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Weixin-Chat-ID |


### x claw weixin send --image

Eine Bildnachricht an den angegebenen Chat senden


- **Beispiele**:

Eine Bildnachricht an den angegebenen Chat senden

```sh
x claw weixin send --chatid <chatid> --image /path/to/image.png
```

- **Verwendung**:

```sh
x claw weixin send --image [OPTIONS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad zur Bilddatei |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Weixin-Chat-ID |


### x claw weixin send --file

Eine Datei an den angegebenen Chat senden


- **Beispiele**:

Eine Datei an den angegebenen Chat senden

```sh
x claw weixin send --chatid <chatid> --file /path/to/file.pdf
```

- **Verwendung**:

```sh
x claw weixin send --file [OPTIONS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad zur Datei |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Weixin-Chat-ID |


### x claw weixin send --video

Eine Videonachricht an den angegebenen Chat senden


- **Beispiele**:

Eine Videonachricht an den angegebenen Chat senden

```sh
x claw weixin send --chatid <chatid> --video /path/to/video.mp4
```

- **Verwendung**:

```sh
x claw weixin send --video [OPTIONS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Pfad zur Videodatei |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | Weixin-Chat-ID |


### x claw weixin get-sent

Gesendete Nachrichtenverläufe für die angegebene Chat-ID abrufen


- **Verwendung**:

```sh
x claw weixin get-sent <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Weixin-Chat-ID |


### x claw weixin get-msg

Nachrichten nach Zeilenbereich abrufen


- **Verwendung**:

```sh
x claw weixin get-msg <#1> <#2> <#3>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Weixin-Chat-ID |
| `#2` | Zeilenbereich (z. B. 100:200) oder Startzeile |
| `#3` | Endzeilennummer (optional, zusammen mit der Startzeile verwendet) |


### x claw weixin unread-count

Anzahl ungelesener Nachrichten anzeigen (gibt die Zahl auf stdout aus)


- **Verwendung**:

```sh
x claw weixin unread-count <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Weixin-Chat-ID |


### x claw weixin recent-msg

Alle zuletzt eingegangenen ungelesenen Nachrichten anzeigen


- **Verwendung**:

```sh
x claw weixin recent-msg <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Weixin-Chat-ID |


### x claw weixin has-unread

Prüfen, ob ungelesene Nachrichten vorhanden sind. Exit-Code 0 bedeutet ja, 1 bedeutet nein. Keine Ausgabe auf stdout; verbrauche den Exit-Code in Skripten mit if oder &&/&#124;&#124;.


- **Beispiele**:

Szenario: Abfragen und nur bei ungelesenen Nachrichten lesen, um leere Durchläufe zu vermeiden

```sh
if x claw weixin has-unread mychatid; then
    x claw weixin recent-msg mychatid
fi

```

- **Verwendung**:

```sh
x claw weixin has-unread <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Weixin-Chat-ID |


### x claw weixin update-offset

Lese-Offset auf die angegebene Zeilennummer setzen und Nachrichten bis zu dieser Zeile als gelesen markieren


- **Beispiele**:

Szenario: Die ersten 100 Nachrichten der Chat-ID als gelesen markieren; beim nächsten Mal ab 101 beginnen

```sh
x claw weixin update-offset mychatid 100
```

- **Verwendung**:

```sh
x claw weixin update-offset <#1> <#2>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Weixin-Chat-ID |
| `#2` | Die Zeilennummer, auf die der Offset aktualisiert werden soll |
