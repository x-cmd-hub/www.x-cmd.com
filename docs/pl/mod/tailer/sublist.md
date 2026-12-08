---
url: /pl/mod/tailer/sublist.md
---
# x tailer sublist

Wypisz wszystkich subskrybentów

## Przykłady

Przykład: wypisz wszystkich subskrybentów

```sh
x tailer sublist /tmp/subscriptions
```

Przykład: pokaż tylko subskrybentów jednorazowych

```sh
x tailer sublist --once /tmp/subscriptions
```

Przykład: pokaż tylko stałych subskrybentów

```sh
x tailer sublist --always /tmp/subscriptions
```

## Użycie

```sh
x tailer sublist [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Ścieżka do katalogu subskrypcji |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--once` | Pokaż tylko subskrybentów jednorazowych |
| `--always` | Pokaż tylko stałych subskrybentów |
