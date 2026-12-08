---
url: /pl/mod/line/args.md
---
# x line args

Grupuje wiersze ze standardowego wejścia w partie po n wierszy i przetwarza każdą partię funkcją powłoki.

## Przykłady

Grupuje po 2 wiersze i wypisuje "group 1 2", "group 3 4", "group 5 6".

```sh
seq 6 | x line args -n 2 'echo group $1 $2'
```

Grupuje po 3 wiersze i wypisuje "batch 1 2 3", "batch 4 5 6", "batch 7 8 9".

```sh
seq 9 | x line args -n 3 'echo batch $1 $2 $3'
```

## Użycie

```sh
x line args
```