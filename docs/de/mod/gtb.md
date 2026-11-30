---
url: /de/mod/gtb.md
---
# x gtb

Gutenberg-Projekt durchsuchen und Bücher ansehen. Für weitere Informationen zum Gutenberg-Projekt besuchen Sie bitte https://www.gutenberg.org/

## Beispiele

Beispiel: Alle verfügbaren Bücher auflisten

```sh
x gtb
```

Beispiel: Nach Büchern von Dumas suchen

```sh
x gtb search Dumas
```

Beispiel: Shakespeare mit interaktiver Benutzeroberfläche suchen

```sh
x gtb search Shakespeare --app
```

Beispiel: Buch mit ID 100 interaktiv durchsuchen

```sh
x gtb show 100
```

Beispiel: Originaltext des Buchs mit ID 100 abrufen

```sh
x gtb txt 100
```

Beispiel: Buch mit ID 100 im Browser öffnen

```sh
x gtb open 100
```

Beispiel: dumas über DDGo suchen

```sh
x gtb : dumas
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gtb search](/de/mod/gtb/search.md) | Bücher nach bestimmten Kriterien suchen |
| [x gtb meta](/de/mod/gtb/meta.md) | Speicherorte der Buchdaten anzeigen und alle Bücher auflisten |
| [x gtb ddgo](/de/mod/gtb/ddgo.md) | Informationen mit DuckDuckGo suchen |
| [x gtb txt](/de/mod/gtb/txt.md) | Den Originaltext des Buches abrufen |
| [x gtb show](/de/mod/gtb/show.md) | Buchinhalt interaktiv durchsuchen |
| [x gtb open](/de/mod/gtb/open.md) | Suchergebnis im Standardbrowser öffnen |
