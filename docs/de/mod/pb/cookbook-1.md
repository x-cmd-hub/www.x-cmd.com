---
url: /de/mod/pb/cookbook-1.md
---

# x pb - Kopieren und Einfügen auf der Kommandozeile

`x pb` ist ein leistungsfähiges Kommandozeilenwerkzeug, mit dem sich Kopier- und Einfügevorgänge in Kommandozeilenumgebungen bequem erledigen lassen. Es kopiert die Ausgabe eines Befehls oder Textinhalte in die Zwischenablage und fügt Inhalte aus der Zwischenablage in die Kommandozeile ein.

## Schnellstart

`x pb` bietet einfache, leicht zu erlernende Befehle:

::::ul
:::li Kopieren
`x pb c <content>` kopiert `<content>` in die Zwischenablage. `<content>` kann ein Textstring oder über eine Pipe gelesene Daten sein
:::

:::li Einfügen
`x pb p` fügt Inhalte aus der Zwischenablage in die Kommandozeile ein
:::
::::

## Anwendungsbeispiele

### Text kopieren

Kopiere den Text "Hello, world!" in die Zwischenablage:

```bash
x pb c "Hello, world!"
```

### Daten aus einer Pipe kopieren

Kopiere die Ausgabe des Befehls `ls -l` in die Zwischenablage:

```bash
ls -l | x pb c
```

Das ist gleichbedeutend mit:

```bash
x pb c < <(ls -l)
```

### Dateiinhalt kopieren

Kopiere den Inhalt der Datei `data.csv` in die Zwischenablage:

```bash
x pb c < data.csv
```

Oder noch kürzer:

```bash
x pb < data.csv
```

### Zwischenablageinhalt einfügen

Füge Inhalte aus der Zwischenablage in die Kommandozeile ein:

```bash
x pb p
```

## Weiterführende Nutzung

`x pb` unterstützt Kurzformen:

::::ul
:::li `x pb c`
Entspricht `x pb --copy` oder `x pb -c`
:::

:::li `x pb p`
Entspricht `x pb --paste` oder `x pb -p`
:::

:::li `x pb cp`
Entspricht `x pb --copy` oder `x pb -c`
:::
::::

## Zusammenfassung

`x pb` bietet einen effizienten und bequemen Weg, Kopier- und Einfügevorgänge auf der Kommandozeile zu erledigen – besonders hilfreich, wenn es um Ausgaben von Befehlen oder das Weitergeben von Daten an andere Programme geht. Seine knappen Befehle und die flexible Nutzung machen es zu einem unverzichtbaren Werkzeug beim Umgang mit Textdaten auf der Kommandozeile.
