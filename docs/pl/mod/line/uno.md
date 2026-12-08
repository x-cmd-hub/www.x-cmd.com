---
url: /pl/mod/line/uno.md
---
# x line uno

Znajdź i wypisz unikalne wiersze ze standardowego wejścia, zachowując kolejność ich pierwszego wystąpienia.

## Przykłady

Przetwórz dwie listy liczb i dodatkowy wiersz, wypisz wiersze występujące tylko raz.

```sh
{ seq 1 3; seq 1 3; echo 2; } | x line uno
```

Pokaż polecenia występujące dokładnie raz tylko w /bin lub tylko w /usr/bin.

```sh
{ ls /bin /usr/bin; } | x line uno
```

## Użycie

```sh
x line uno
```