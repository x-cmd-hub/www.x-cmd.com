---
url: /pl/mod/line/wrap.md
---
# x line wrap

Otocz prefiksem i sufiksem każdy wiersz ze standardowego wejścia.


::: tip
Skryptowanie: `wrap_`
:::


## Przykłady

Otwórz każdy wiersz nawiasem kwadratowym.

```sh
seq 3 | x line wrap "[" "]"
```

Otwórz każdy wiersz cudzysłowem.

```sh
seq 3 | x line wrap "\"" "\""
```

## Użycie

```sh
x line wrap
```