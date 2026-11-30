---
url: /de/mod/ps/tree.md
---
# x ps tree

Prozessbaum mittels BFS-Traversierung anzeigen.

Unterstützt mehrere Ausgabeformate und kann anhand von stdout automatisch erkannt werden.

## Beispiele

Beispiel: Prozessbaum von PID 1 anzeigen (Standardausgabe TSV)

```sh
x ps tree 1
```

Beispiel: Ausgabe im CSV-Format

```sh
x ps tree 1 --csv
```

Beispiel: Nur die PIDs der Kindprozesse ausgeben

```sh
x ps tree 1 --pidlist
```

Beispiel: Umgekehrte Ausgabe (vom Blatt zur Wurzel)

```sh
x ps tree 1 --reverse
```

Beispiel: Mit interaktiver Benutzeroberfläche anzeigen

```sh
x ps tree 1 --app
```

## Verwendung

```sh
x ps tree <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Wurzel-PID für die Baumdurchlaufung (Standard: 1) |
