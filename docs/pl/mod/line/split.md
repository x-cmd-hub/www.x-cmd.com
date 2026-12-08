---
url: /pl/mod/line/split.md
---
# x line split

Podziel ciąg według określonego separatora i wypisz każdy element w osobnym wierszu.


::: tip
Skryptowanie: `split_`
:::


## Przykłady

Podziel ciąg rozdzielony średnikami.

```sh
x line split ";" "a;b;c"
```

Podziel według separatora złożonego z kilku znaków.

```sh
x line split "::" "one::two::three"
```

## Użycie

```sh
x line split
```