---
url: /pl/mod/line/arg1.md
---
# x line arg1

Przekazuje każdy wiersz ze standardowego wejścia jako $1 do funkcji powłoki, po jednym wierszu.

## Przykłady

Dodaje prefiks "item" do każdego wiersza (wypisuje "item 1", "item 2" itd.).

```sh
seq 5 | x line arg1 'echo item $1'
```

Przetwarza każdy wiersz i pokazuje wartość $1.

```sh
printf "%s\n" a b c | x line arg1 'echo got $1'
```

## Użycie

```sh
x line arg1
```