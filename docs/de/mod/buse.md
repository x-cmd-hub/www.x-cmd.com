---
url: /de/mod/buse.md
---
# x buse

browser-use ermöglicht es Benutzern, den Browser mittels KI über natürliche Sprache zu steuern und Benutzeranweisungen automatisch in Browseraktionen umzusetzen, ohne komplexen Code schreiben zu müssen.

Projektquelle: https://github.com/browser-use/browser-use


::: tip Sie benötigen mindestens einen gültigen KI-Modell-API-Schlüssel (z. B. von OpenAI, Gemini, Grok oder DeepSeek), der vor der Verwendung konfiguriert sein muss. Zum Beispiel:
- Mit Konfigurationsbefehlen:
  - x gemini --cfg set apikey=xxx
  - x openai --cfg set apikey=xxx
- Oder durch Setzen von Umgebungsvariablen:
  - export GOOGLE_API_KEY=xxx
  - export OPENAI_API_KEY=xxx
:::


## Beispiele

Startet die interaktive Terminal-UI, in der Sie den Browser mit natürlichen Sprachbefehlen steuern können

```sh
x buse
```

Initialisierung der buse-Modulkonfiguration über interaktive Abfragen

```sh
x buse --init
```

Eine einzelne Aufgabe direkt ausführen, ohne in den interaktiven Modus zu wechseln

```sh
x buse -p "Search for OpenAI documentation and take a screenshot"
```

Die Verwendung des GPT-Modells angeben

```sh
x buse --model gpt-5-mini
```

## Verwendung

```sh
x buse [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--model` |  | Zu verwendendes Modell (z. B. gpt-4o, gemini-2.0-flash) |
| `--window-width` |  | Breite des Browserfensters |
| `--window-height` |  | Höhe des Browserfensters |
| `--user-data-dir` |  | Pfad zum Chrome-Benutzerdatenverzeichnis |
| `--profile-directory` |  | Angeben, welches Profil im Benutzerdatenverzeichnis verwendet wird |
| `--cdp-url` |  | Über eine CDP-URL mit einem vorhandenen Chrome verbinden |
| `--prompt`, `-p` |  | Eine einzelne Aufgabe über den Schalter --prompt ausführen |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--debug` | Ausführliches Startprotokoll aktivieren |
| `--headless` | Browser im Headless-Modus ausführen |
| `--mcp` | Als MCP-Server ausführen (stellt JSON-RPC über stdin/stdout bereit) |
| `--version` | browser-use-Version ausgeben |
| `--install` | browser-use, den Chromium-Browser und alle erforderlichen Systemabhängigkeiten installieren. |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x buse init](/de/mod/buse/init.md) | Initialisierung der buse-Modulkonfiguration durch interaktive Abfragen |
| [x buse cfg](/de/mod/buse/cfg.md) | Konfigurationsdateien und Einstellungen des buse-Moduls verwalten |
| [x buse cur](/de/mod/buse/cur.md) | Standardwerte für die aktuelle buse-Sitzung verwalten |
