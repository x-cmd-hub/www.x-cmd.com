---
url: /de/mod/line/minus.md
---
# x line minus

Zeilen aus stdin filtern und Zeilen entfernen, die den angegebenen Mustern entsprechen.

## Beispiele

Die Zeile mit '2' aus der Sequenz 1 bis 5 entfernen.

```sh
seq 5 | x line minus 2
```

Mehrere Zeilen (3, 5, 7) aus der Sequenz entfernen.

```sh
seq 10 | x line minus 3 5 7
```

## Verwendung

```sh
x line minus
```