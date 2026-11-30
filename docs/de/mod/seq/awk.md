---
url: /de/mod/seq/awk.md
---
# x seq awk

Mit `x seq awk <range> '<awk-body>'` wird ein vollständiges awk-Programm ausgeführt. Die Iteration steuert awk intern. Der awk-Rumpf sollte den Rumpf einer Funktion `iter(e)` definieren (Standard: `{ print e; }`). BEGIN/END-Blöcke können für Initialisierung und Abschluss angegeben werden.

## Beispiele

Gibt im vollständigen awk-Modus 2, 4, 6, 8, 10 aus.

```sh
x seq awk 1:5 '{ print e * 2; }'
```

Berechnet die Summe von 1..5 und gibt das Ergebnis aus.

```sh
x seq awk 1:5 '{ sum += e } END { print "sum =", sum }'
```

## Verwendung

```sh
x seq awk
```