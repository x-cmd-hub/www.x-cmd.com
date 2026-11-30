---
url: /de/mod/line/duo.md
---
# x line duo

Doppelte Zeilen aus der Standardeingabe finden und ausgeben, wobei die Reihenfolge ihres zweiten Auftretens erhalten bleibt. Unterstützt `-f field` zur Prüfung eines bestimmten Felds und `-s separator` für einen benutzerdefinierten Feldtrenner.

## Beispiele

Zwei Listen (1,2,3 und 5,4,3) verarbeiten, Duplikate (3) beim 2. Auftreten ausgeben.

```sh
{ seq 1 3; seq 5 -1 3; } | x line duo
```

Befehle anzeigen, die in /bin und /usr/bin mehr als einmal vorkommen.

```sh
{ ls /bin /usr/bin; } | x line duo
```

## Verwendung

```sh
x line duo
```