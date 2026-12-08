---
url: /pl/mod/line/fromcolon.md
---
# x line fromcolon

Przetwórz ciąg rozdzielony dwukropkami i wypisz każdy element w osobnym wierszu.


::: tip
Skryptowanie: `fromcolon_`
:::


## Przykłady

Przetwórz wartości rozdzielone dwukropkami, każdą wypisz w osobnym wierszu.

```sh
x line fromcolon "a:b:c:d"
```

Przetwórz zmienną środowiskową PATH.

```sh
x line fromcolon "$PATH"
```

## Użycie

```sh
x line fromcolon
```