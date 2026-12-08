---
url: /pl/mod/epoch/river.md
---
# x epoch river

Kilka współrzędnych na rzece czasu

## Przykłady

Przykład: wypisz lata referencyjne wraz z ich wartościami epoch (TSV przy potoku, automatyczne wyrównanie na tty)

```sh
x epoch river
```

Przykład: przekierować do column, aby uzyskać tabelę (--tsv = -s $'\t')

```sh
x epoch river | x column -t --tsv
```

## Użycie

```sh
x epoch river
```