---
url: /pl/mod/line/uni.md
---
# x line uni

Usuń duplikaty ze standardowego wejścia i wypisz tylko pierwsze wystąpienie. Używa zbioru dla wyszukiwania w O(1), szybciej niż `sort | uniq`.

## Przykłady

Usuń duplikaty z dwóch list liczb (1, 2, 3 i 3, 2, 1) i wypisz unikalną sekwencję 1, 2, 3.

```sh
{ seq 1 3; seq 3 1; } | x line uni
```

Pokaż wszystkie polecenia w /bin i /usr/bin, każde polecenie wymienione tylko raz.

```sh
{ ls /bin /usr/bin; } | x line uni
```

## Użycie

```sh
x line uni
```