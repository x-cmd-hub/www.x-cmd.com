---
url: /de/mod/agent/request.md
---
# <span class="flex items-center justify-between gap-1"><span>x agent</span> <span class="text-x-brand">🔥</span></span> request

Einmalige nicht interaktive KI-Aufgabe — führt nach dem Senden des Prompts automatisch Befehle aus, bearbeitet Dateien und beendet sich


::: tip Auswahl zwischen request und job:
- request: Einmalige Frage-Antwort, z. B. "explain code", "generate regex"


- job: Komplexe Langzeitaufgaben mit automatischer Iteration, z. B. "refactor entire module"
:::

::: tip Sicherheits- und Berechtigungshinweis:
`x agent request` ist für unbeaufsichtigte Ausführung konzipiert und aktiviert die Auto-Ausführungsberechtigungen des KI-Tools:


- Claude: `--dangerously-skip-permissions`
- Codex: `--dangerously-bypass-approvals-and-sandbox`
- Cursor/Gemini/Kimi usw.: entsprechende yolo- / Auto-Approve-Modi



Das bedeutet, die KI führt Befehle aus, liest/schreibt Dateien und ändert Code **ohne Rückfrage**.



Nur in isolierten Umgebungen, Containern, CI oder lokalen Projekten mit Backup empfohlen.
:::


## Beispiele

Beispiel: Einmalige Frage-Antwort — Code erklären

```sh
x agent request "Explain this code"
```

Beispiel: Bestimmtes KI-Tool + Codedatei zur Überprüfung anhängen

```sh
x agent request --harness claude --file main.py "Review and suggest improvements"
```

Beispiel: Mehrere Dateien anhängen, um API-Dokumentation zu erstellen

```sh
x agent request -f api.ts -f types.ts "Generate API documentation"
```

Beispiel: Inhalt erzeugen und in Datei speichern (Überschreiben erzwingen)

```sh
x agent request --output result.md --overwrite "Write a README"
```

Beispiel: JSON-Ausgabe zur Skriptverarbeitung anfordern

```sh
x agent request --json "List all exported functions in this module"
```

Beispiel: Arbeitsverzeichnis binden, KI kann Projektdateien lesen/schreiben

```sh
x agent request --workspace ./myproject "Analyze codebase structure"
```

Beispiel: Einfache Konvertierung, Denken überspringen um Token zu sparen

```sh
x agent request --no-thinking "Convert 2024-01-15 to Unix timestamp"
```

Beispiel: Analyse im Nur-Lesen-Modus, keine Dateimodifikation oder Befehlsausführung

```sh
x agent request --tool read-only --file main.py "Explain how this module works"
```

Beispiel: Datei-Lese-/Schreibzugriff erlaubt, aber keine Befehlsausführung

```sh
x agent request --tool read-write --workspace ./myproject "Refactor the config loader"
```

Beispiel: Pipe-Eingabe + KI-Analyse

```sh
echo "Error log content" | x agent request --pipe "Analyze this error"
```

## Verwendung

```sh
x agent request [OPTIONS] [FLAGS] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | Prompt-Inhalt, unterstützt Aufgabenbeschreibung in natürlicher Sprache |


## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--harness` |  | KI-Tool angeben (Standardkonfiguration überschreiben) |
| `-f`, `--file` |  | Datei an den Prompt anhängen; Dateiinhalt wird in den Prompt eingefügt (mehrfach verwendbar) |
| `-o`, `--output` |  | KI-Antwort in angegebene Datei speichern; mit --overwrite erzwingen |
| `--tool` |  | Grobkörnige Begrenzung der AI-Aktionen. 'all' als Standard bedeutet keine Begrenzung.

Wird nur von den Harnesses x-chat und claude unterstützt; andere Harnesses ignorieren es mit Warnung.

Verfügbare Werte:
- all: keine Begrenzung (Standard), behält die ursprünglichen Auto-Ausführungsberechtigungen jedes Harnesses
- read-only: nur Lesen/Suchen (Dateien lesen, grep/glob, Websuche); keine Dateimodifikation, keine Befehlsausführung
- read-write: read-only + Datei-Lese-/Schreibzugriff; keine Befehlsausführung |
| `--stdout-file` |  | Standardausgabe der KI-Ausführung in Datei erfassen |
| `--stderr-file` |  | Fehlerausgabe der KI-Ausführung in Datei erfassen |
| `--timeout` |  | Zeitüberschreitung der Anfrage in Sekunden, 0 bedeutet kein Timeout |
| `--workspace` |  | Arbeitsverzeichnis binden, Zustandsspeicher aktivieren; KI kann dort Zustandsdateien erstellen/lesen |
| `--session-desc` |  | Beschreibung der aktuellen Session anpassen |
| `--reference-workspace` |  | Externen Workspace als schreibgeschützten Kontext referenzieren; externes Verzeichnis wird nicht geändert |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--overwrite` | Bestehende Ausgabedatei erzwingen (mit --output verwenden) |
| `--debug` | Rohe JSON- und Ereignisprotokolle ausgeben zur Fehlersuche |
| `--json` | JSON-formatierte Ausgabe der KI anfordern zur Skriptverarbeitung |
| `--pipe` | Inhalt aus Pipe/Standardinput lesen und an den Prompt anhängen |
| `--new-workspace-session` | Workspace binden, aber bei jeder Anfrage eine neue Session erstellen |
| `--no-thinking` | KI-Denkvorgang überspringen, Ergebnis direkt ausgeben (spart Token) |
