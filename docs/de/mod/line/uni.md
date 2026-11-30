---
url: /de/mod/line/uni.md
---
# x line uni

Zeilen aus der Standardeingabe deduplizieren und nur das erste Vorkommen ausgeben. Verwendet eine Menge für O(1)-Lookup, schneller als `sort | uniq`.

## Beispiele

Zwei Zahlenlisten deduplizieren (1, 2, 3 und 3, 2, 1), eindeutige Folge 1, 2, 3 ausgeben.

```sh
{ seq 1 3; seq 3 1; } | x line uni
```

Alle Befehle in /bin und /usr/bin anzeigen, jeder Befehl nur einmal.

```sh
{ ls /bin /usr/bin; } | x line uni
```

## Verwendung

```sh
x line uni
```