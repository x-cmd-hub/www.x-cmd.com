---
url: /de/mod/lms/chat.md
---
# x lms chat

Mit LM Studio chatten

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x lms chat request](#x-lms-chat-request) | Eine Anfrage senden |


### x lms chat request

Eine Anfrage senden


- **Verwendung**:

```sh
x lms chat request [OPTIONS] [FLAGS] [SUB_COMMAND] <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Der Inhalt der Parameter wird mit Leerzeichen verbunden und als Frage an die KI gesendet |


- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--temperature`, `-t` |  | Steuert die Vielfalt der modellgenerierten Ergebnisse. Der Wert muss größer oder gleich 0 sein. Je höher die Temperatur, desto zufälliger wird das Modell. |
| `--seed` |  | Steuert die Reproduzierbarkeit des Auftrags. Derselbe Seed mit denselben Auftragsparametern sollte dieselben Ergebnisse liefern, kann in seltenen Fällen aber abweichen. Wird kein Seed angegeben, wird einer für Sie erzeugt. |
| `--maxtoken` |  | Steuert die maximale Tokenlänge der Modellantwort |
| `--jina` |  | Über den Jina Reader den Inhalt der Webseite als Kontext an die KI senden |
| `--ddgo` |  | ddgo-Suchergebnisse als Kontext an die KI senden |
| `--tldr` |  | tldr-Inhalt als Kontext an die KI senden |
| `--eval` |  | Ausführungsergebnisse des Befehls als Kontext an die KI senden |
| `-e` |  | Den Wert der Variablen als Kontext an die KI senden |
| `--file`, `-f` |  | Dateiinhalt als Kontext an die KI senden |
| `--kv` |  | Schlüssel-Wert-Paare als Kontext an die KI senden |
| `--session` |  | Session-Wert angeben |
| `--minion` |  | Minion-Datei angeben |
| `--history`, `-n` |  | Anzahl der als Kontext übergebenen Verlaufseinträge angeben |
| `--model` |  | KI-Modell angeben |
| `-p`, `--pipe` |  | Angeben, ob der Inhalt aus der Pipe verwendet werden soll |
| `--tool`, `--allowed-tools` |  | Kommagetrennte Liste der erlaubten Werkzeugnamen (z. B. "writefile,writefile,shcmd") |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `-P`, `--nopipe` | Angeben, dass der Inhalt aus der Pipe nicht verwendet werden soll |
| `-c` | Vor dem Senden an die KI den Inhalt der Anfrage bestätigen |
| `--edit` | Inhalt der Anfrage im Terminal bearbeiten |
| `--question` | Inhalt der Anfrage |
| `--reasoning` | Denkfrozess der KI anzeigen |
| `--no-reasoning` | Denkfrozess der KI nicht anzeigen, standardmäßig aktiviert |
| `--stream` | Streaming-Ausgabe verwenden, standardmäßig aktiviert |
| `--no-stream` | Keine Streaming-Ausgabe verwenden |
| `--require-question` | Leeren Anfrageinhalt zulassen |
| `--start-with-repl` | Vor dem Senden der Anfrage in den REPL-Modus wechseln |
| `--end-with-repl` | Nach dem Senden der Anfrage in den REPL-Modus wechseln (Standardverhalten im interaktiven Modus) |
| `--start-without-repl` | Vor dem Senden der Anfrage nicht in den REPL-Modus wechseln |
| `--end-without-repl` | Nach dem Senden der Anfrage nicht in den REPL-Modus wechseln |
| `--without-repl` | REPL-Modus nicht starten |


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x lms chat request request](#x-lms-chat-request-request) |  |


### x lms chat request request




- **Verwendung**:

```sh
x lms chat request request
```