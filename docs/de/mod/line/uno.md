---
url: /de/mod/line/uno.md
---
# x line uno

Eindeutige Zeilen aus der Standardeingabe finden und ausgeben, wobei die Reihenfolge ihres ersten Auftretens erhalten bleibt.

## Beispiele

Zwei Zahlenlisten und eine zusätzliche Zeile verarbeiten, nur einmal vorkommende Zeilen ausgeben.

```sh
{ seq 1 3; seq 1 3; echo 2; } | x line uno
```

Befehle anzeigen, die nur in /bin oder /usr/bin genau einmal vorkommen.

```sh
{ ls /bin /usr/bin; } | x line uno
```

## Verwendung

```sh
x line uno
```