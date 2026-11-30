---
url: /de/mod/gg.md
---
# x gg

Das Web mit Google Gemini AI durchsuchen. Kombiniert Google Search mit KI-generierten Antworten.

Unterstützt mehrere Ausgabeformate (Markdown, Rohtext), Quellenangaben und Modellauswahl.

Ergebnisse werden standardmäßig 1 Stunde zwischengespeichert.


::: tip Ausgabeformate:
--md: Markdown-Format (Standard in TTY)

--raw: Einfacher Text ohne Formatierung

--source: Quellen-URLs einschließen (Standard: gleichzeitiger Modus)

--source-detail: Quellen mit Inhaltsvorschau einschließen

--source-raw: Nur Quellen-URLs einschließen

--no-source: Keine Quellen-URLs



Modelle: gemini-2.5-pro, gemini-2.5-flash, gemini-2.0-flash

Anbieter: gemini (Standard), hub
:::


## Beispiele

Beispiel: Einführung in x-cmd suchen

```sh
x gg "What is x-cmd?"
```

Beispiel: Suche ohne Quellen-URLs

```sh
x gg --no-source "Who won the euro 2024?"
```

Beispiel: Antwort im Markdown-Format erhalten

```sh
x gg --md "Explain quantum computing"
```

Beispiel: Rohtextausgabe ohne Formatierung erhalten

```sh
x gg --raw "Current bitcoin price"
```

Beispiel: Suche mit Quellen-URLs

```sh
x gg --source "Latest AI news"
```

Beispiel: Suche mit detaillierten Quelleninhalten

```sh
x gg --source-detail "Python tutorial"
```

Beispiel: Bestimmtes Modell für komplexe Fragen verwenden

```sh
x gg --model gemini-2.5-pro "Complex math problem"
```

Beispiel: Flash-Modell für eine schnellere Antwort verwenden

```sh
x gg --model gemini-2.5-flash "Quick answer"
```

Beispiel: Cache-Zeit auf 5 Minuten setzen

```sh
x gg --cache-time 5m "Weather today"
```

Beispiel: Cache-Zeit für stabile Inhalte auf 1 Tag setzen

```sh
x gg --cache-time 1d "Historical facts"
```

Beispiel: Anbieter hub für die Unternehmenssuche verwenden

```sh
x gg --provider hub "Enterprise search"
```

Beispiel: Text per Pipe an gg zur Erklärung übergeben

```sh
echo "Explain this code" | x gg --md
```

## Verwendung

```sh
x gg <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Suchanfrage oder angeforderter Inhalt |
