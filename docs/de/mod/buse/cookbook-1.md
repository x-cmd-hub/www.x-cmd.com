---
url: /de/mod/buse/cookbook-1.md
---

# Den Browser mit natürlicher Sprache steuern

`x buse` ist ein erweitertes Modul für das Projekt [browser-use](https://github.com/browser-use/browser-use). Es verbindet KI und Kommandozeile und lässt dich **den Browser mit einem einzigen Befehl in natürlicher Sprache Aufgaben erledigen** – Webseiten öffnen, Inhalte suchen, Screenshots machen, Formulare ausfüllen und sogar navigieren und auf Schaltflächen klicken.

::: tip
Beim ersten Mal empfiehlt es sich, `x buse --init` auszuführen, um Standardmodell und Optionen festzulegen
:::

## Voraussetzungen

Bevor du `x buse` einsetzt, stelle sicher, dass diese Grundvoraussetzungen erfüllt sind:

::::ul
:::li `browser-use` und seine Abhängigkeiten installieren
Dazu gehören Python, der Chrome-Browser von Playwright und mehr. Ist `browser-use` lokal nicht vorhanden, installiert `x buse` es automatisch für dich.
:::

:::li Einen API-Key für ein KI-Modell haben
Mindestens ein verfügbarer API-Key für ein KI-Modell (etwa OpenAI, Gemini, Grok, DeepSeek).
:::
::::

## Grundlegende Nutzung

### Interaktive Konsole starten

```bash
x buse
```

Du landest in einer interaktiven TUI und gibst Befehle in natürlicher Sprache ein, um den Browser direkt zu steuern, etwa "Öffne die offizielle Website von OpenAI und mach einen Screenshot". Der Befehl wird vom KI-Modell interpretiert, und Chrome wird über CDP gesteuert, um zu klicken, Screenshots zu machen und andere Aktionen auszuführen.

### Konfiguration mit `--init` anlegen

Beim ersten Mal empfiehlt es sich, Folgendes auszuführen:

```bash
x buse --init
```

Dieser Befehl führt dich durch die Einrichtung des Standardmodells, der Frage nach dem Headless-Modus und der Frage, ob der MCP-Modus aktiviert werden soll. Nach der Konfiguration wird sie im Konfigurationssystem von x-cmd gespeichert und für spätere Aufrufe wiederverwendet.

### Aufgaben mit einem bestimmten KI-Modell ausführen

```bash
x buse --model gpt-4o
```

Wenn kein Modell ausdrücklich angegeben ist, liest das System die Modellkonfiguration aus den Einstellungen oder fällt auf `gemini-2.0-flash` zurück.

Du kannst über `--model` auch andere Modellnamen übergeben (sofern du den passenden API-Key hinterlegt hast):

::::ul
:::li `gpt-4o`
Modell von OpenAI
:::

:::li `gemini-pro` / `gemini-2.0-flash`
Modell von Google
:::

:::li `deepseek-coder`
Modell von DeepSeek
:::
::::

## Einzelne Aufgaben direkt ausführen (Prompt-Modus)

Du kannst die interaktive Oberfläche überspringen und den Aufgabenbefehl direkt in die Kommandozeile schreiben:

```bash
x buse -p "Suche nach 'Verwendung von Python-Dekoratoren' und mache einen Screenshot der ersten Ergebnisseite"
```

Das erledigt automatisch:

::::ol
:::li Browser starten
:::

:::li Suche ausführen
:::

:::li Suchergebnisse finden und screenshotten
:::

:::li Datei im lokalen Verzeichnis speichern
:::
::::

## Fortgeschrittene Funktionen

### Browser im Headless-Modus ausführen

So nutzt du den Headless-Modus des Browsers:

```bash
x buse --headless
```

::: tip
Der Headless-Modus eignet sich für Automatisierungsaufgaben, CI-Umgebungen oder die Ausführung von Skripten auf Servern
:::

### MCP-Modus für die Systemintegration nutzen

Der MCP-Modus (Machine Command Protocol) stellt eine JSON-RPC-Schnittstelle über Standardein- und -ausgabe (stdin/stdout) bereit.

Damit lässt sich `x buse` in größere Systeme einbetten, etwa:

::::ul
:::li Integration mit Backend-Diensten
:::

:::li Zugriff auf Web-Control-Panels
:::

:::li Einbettung in VS-Code-Plugins oder GUI-Frontends
:::
::::

MCP-Modus starten:

```bash
x buse --mcp
```

Du kannst Standard-JSON-RPC-Anfragen über stdin senden, etwa:

```json
{
  "method": "run",
  "params": {
    "prompt": "Öffne GitHub und mach einen Screenshot"
  }
}
```

### Eigene Browser-Parameter

Du kannst Fenstergröße, Profilverzeichnis und andere Optionen anpassen:

```bash
x buse --window-width 1280 --window-height 720
x buse --user-data-dir ~/.config/buse/chrome --profile-directory Default
```

Oder du verbindest dich mit deiner bereits laufenden Chrome-Instanz (der Debug-Port muss dafür aktiviert sein):

```bash
x buse --cdp-url http://localhost:9222
```

## Mit Shell-Skripten automatisieren

Über das Format `x buse -p` bindest du es mühelos in Bash-Skripte ein:

```bash
#!/bin/bash

keyword="$1"

x buse -p "Suche nach $keyword und mache einen Screenshot des ersten Ergebnisses"
```

Nach dem Speichern als `screenshot.sh` führst du aus:

```bash
chmod +x screenshot.sh
./screenshot.sh "linux command cheat sheet"
```

## Konfigurationsverwaltung und API-Keys der Modelle

Du kannst für jedes Modell einen eigenen API-Key setzen:

```bash
x openai --cur set apikey=sk-xxx
x gemini --cur set apikey=xxx
x grok --cur set apikey=xxx
x deepseek --cur set apikey=xxx
```

Aktuelle Einstellungen ansehen:

```bash
x buse --cur
```

Standardmodell ändern:

```bash
x buse --cfg set model=gpt-4o
```

## Häufige Fragen und Fehlerbehebung

::::ul
:::li Du wirst nach einem fehlenden API-Key gefragt?
Prüfe, ob du die Umgebungsvariable `OPENAI_API_KEY` gesetzt hast oder den Key über `x xxx --cfg set apikey` konfiguriert hast.
:::

:::li Kein Screenshot oder kein Klick möglich?
Das liegt möglicherweise an unvollständig geladenen Seiten oder einem fehlgeschlagenen CDP-Aufruf. Probiere es im Betrieb ohne Headless-Modus aus, um zu beobachten, was passiert:

```bash
x buse --headless
```
:::
::::
