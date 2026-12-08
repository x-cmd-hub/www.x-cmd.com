---
url: /pl/mod/line/from.md
---
# x line from

Parsuje ciąg rozdzielony i wypisuje każdy element w nowym wierszu. Automatycznie wykrywa dwukropek, przecinek lub spację jako separator.


::: tip
Skryptowanie: `from_`
:::


## Przykłady

Przetwórz ciąg rozdzielony dwukropkami.

```sh
x line from "a:b:c"
```

Przetwórz ciąg rozdzielony przecinkami.

```sh
x line from "a,b,c"
```

## Użycie

```sh
x line from
```