---
url: /pl/mod/line/contain.md
---
# x line contain

Sprawdza, czy plik lub standardowe wejście zawiera szukany ciąg, zwraca 0, jeśli znaleziono.

## Przykłady

Sprawdza, czy plik zawiera "pattern", i wypisuje "found", jeśli tak.

```sh
x line contain pattern /path/to/file && echo "found"
```

## Użycie

```sh
x line contain
```