---
url: /de/mod/line/arg1.md
---
# x line arg1

Jede Zeile aus stdin einzeln als $1 an eine Shell-Funktion übergeben.

## Beispiele

Jeder Zeile das Präfix "item" hinzufügen (gibt "item 1", "item 2" usw. aus).

```sh
seq 5 | x line arg1 'echo item $1'
```

Jede Zeile verarbeiten und den Wert von $1 anzeigen.

```sh
printf "%s\n" a b c | x line arg1 'echo got $1'
```

## Verwendung

```sh
x line arg1
```