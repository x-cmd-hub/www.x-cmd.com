---
url: /de/mod/line/args.md
---
# x line args

Zeilen aus stdin in Gruppen von n Zeilen zusammenfassen und jede Gruppe mit einer Shell-Funktion verarbeiten.

## Beispiele

Je 2 Zeilen gruppieren, Ausgabe "group 1 2", "group 3 4", "group 5 6".

```sh
seq 6 | x line args -n 2 'echo group $1 $2'
```

Je 3 Zeilen gruppieren, Ausgabe "batch 1 2 3", "batch 4 5 6", "batch 7 8 9".

```sh
seq 9 | x line args -n 3 'echo batch $1 $2 $3'
```

## Verwendung

```sh
x line args
```