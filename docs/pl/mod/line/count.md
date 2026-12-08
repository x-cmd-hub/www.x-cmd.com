---
url: /pl/mod/line/count.md
---
# x line count

Liczy wiersze ze standardowego wejścia lub plików, jak `wc -l`, ale wypisuje tylko liczbę.


::: tip
Skryptowanie: `count_`
:::


## Przykłady

Liczy wiersze w wielu plikach (wypisuje sumę).

```sh
x line count LICENSE .gitignore
```

Liczy wiersze ze standardowego wejścia.

```sh
x line count <LICENSE
```

## Użycie

```sh
x line count
```