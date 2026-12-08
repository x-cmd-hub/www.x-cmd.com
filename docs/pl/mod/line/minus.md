---
url: /pl/mod/line/minus.md
---
# x line minus

Filtruje wiersze ze standardowego wejścia, usuwając te pasujące do podanych wzorców.

## Przykłady

Usuwa wiersz zawierający '2' z ciągu od 1 do 5.

```sh
seq 5 | x line minus 2
```

Usuwa wiele wierszy (3, 5, 7) z ciągu.

```sh
seq 10 | x line minus 3 5 7
```

## Użycie

```sh
x line minus
```