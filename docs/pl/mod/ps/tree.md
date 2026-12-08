---
url: /pl/mod/ps/tree.md
---
# x ps tree

Wyświetlanie drzewa procesów przy użyciu przechodzenia BFS.

Obsługuje wiele formatów wyjścia i może być automatycznie wykrywany na podstawie stdout.

## Przykłady

Przykład: pokaż drzewo procesu PID 1 (domyślne wyjście TSV)

```sh
x ps tree 1
```

Przykład: wyjście w formacie CSV

```sh
x ps tree 1 --csv
```

Przykład: wypisz tylko identyfikatory procesów potomnych

```sh
x ps tree 1 --pidlist
```

Przykład: wyjście odwrotne (od liścia do korzenia)

```sh
x ps tree 1 --reverse
```

Przykład: wyświetlanie w interaktywnym interfejsie użytkownika

```sh
x ps tree 1 --app
```

## Użycie

```sh
x ps tree <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Główny PID dla przechodzenia drzewa (domyślnie: 1) |
