---
url: /de/mod/pandoc.md
---
# x pandoc

pandoc ist ein Open-Source-Dokumentkonvertierungswerkzeug, das Dateien zwischen verschiedenen Formaten wie Markdown, HTML und PDF umwandeln kann.

Dieses Modul verwendet bevorzugt den pandoc-Befehl aus der aktuellen Umgebung. Falls nicht vorhanden, hilft es dem Benutzer, pandoc automatisch herunterzuladen und zu verwenden.

## Beispiele

Eine Markdown-Datei in eine HTML-Datei konvertieren

```sh
x pandoc -s input.md -o output.html
```

Eine Webseite in Markdown konvertieren

```sh
x pandoc -s -r html http://www.gnu.org/software/make -o test.md
```

Alle unterstützten Eingabeformate auflisten

```sh
x pandoc --list-input-formats
```

Äquivalent zum Befehl `pandoc --help`

```sh
x pandoc -- -help
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x pandoc --](/de/mod/pandoc/--.md) | Den Befehl 'pandoc' direkt ausführen |
