---
url: /de/mod/lsof.md
---
# x lsof

Ein erweitertes Modul für lsof, das eine intuitivere interaktive Erfahrung und eine flexiblere Datenausgabe bietet.

Es unterstützt das Anzeigen geöffneter Dateien in einer TUI-Anwendung, integriert fzf für die interaktive Suche und ermöglicht den Export der Ergebnisse im TSV-, CSV- oder Rohdatenformat zur Weiterverarbeitung.

## Beispiele

Zeigt geöffnete Dateien in einer interaktiven TUI-App an, wenn die Ausgabe an ein Terminal geht, andernfalls im TSV-Format

```sh
x lsof
```

Öffnete Dateien mit fzf interaktiv durchsuchen und anzeigen

```sh
x lsof fz
```

Öffnete Dateien im TSV-Format (Tabellengetrennte Werte) auflisten

```sh
x lsof --tsv
```

Öffnete Dateien in einer TUI-Anwendung anzeigen

```sh
x lsof --app
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x lsof fz](/de/mod/lsof/fz.md) | Öffnete Dateien mit fzf interaktiv durchsuchen und anzeigen |
