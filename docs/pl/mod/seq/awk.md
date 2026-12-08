---
url: /pl/mod/seq/awk.md
---
# x seq awk

Użyj `x seq awk <range> '<awk-body>'`, aby uruchomić pełny program awk. Iteracją steruje wewnętrznie awk. Treść awk powinna definiować treść funkcji `iter(e)` (domyślnie: `{ print e; }`). Możesz też dołączyć bloki BEGIN/END dla inicjalizacji i zakończenia.

## Przykłady

Wypisuje 2, 4, 6, 8, 10 w trybie pełnym awk.

```sh
x seq awk 1:5 '{ print e * 2; }'
```

Oblicza sumę 1..5 i wypisuje wynik.

```sh
x seq awk 1:5 '{ sum += e } END { print "sum =", sum }'
```

## Użycie

```sh
x seq awk
```