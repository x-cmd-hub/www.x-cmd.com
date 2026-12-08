---
url: /pl/mod/line/indexof.md
---
# x line indexof

Znajdź numer wiersza, w którym w pliku lub na standardowym wejściu po raz pierwszy występuje szukany ciąg.


::: tip
Skryptowanie: `indexof_` (obsługuje tryb `--awk`/`--sh`)
:::


## Przykłady

Znajdź numer wiersza "hello" na standardowym wejściu.

```sh
x line indexof hello <<EOF hello world this is a test EOF
```

Znajdź numer wiersza "pattern" w pliku.

```sh
x line indexof pattern /path/to/file
```

## Użycie

```sh
x line indexof
```