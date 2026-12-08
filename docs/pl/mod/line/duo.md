---
url: /pl/mod/line/duo.md
---
# x line duo

Znajdź i wypisz zduplikowane wiersze ze standardowego wejścia, zachowując kolejność ich drugiego wystąpienia. Obsługuje `-f field` do sprawdzania konkretnego pola oraz `-s separator` jako niestandardowy separator pól.

## Przykłady

Przetwórz dwie listy (1,2,3 i 5,4,3) i wypisz duplikaty (3) przy drugim wystąpieniu.

```sh
{ seq 1 3; seq 5 -1 3; } | x line duo
```

Pokaż polecenia występujące więcej niż raz w /bin i /usr/bin.

```sh
{ ls /bin /usr/bin; } | x line duo
```

## Użycie

```sh
x line duo
```