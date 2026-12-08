---
url: /pl/mod/cht.md
---
# x cht

Treść pochodzi z cheat.sh. W porównaniu z dokumentacją ten moduł dostarcza wyczerpujących, a zarazem zwięzłych przykładów użycia, łatwych do znalezienia, podobnie do ściąg.

## Przykłady

Przykład: pobierz ściągę dla polecenia ls

```sh
x cht ls
```

Przykład: pobierz ściągę dla języka Python

```sh
x cht python
```

Przykład: pobierz przykłady związane z hello w Pythonie

```sh
x cht python/hello
```

Przykład: wyszukaj ściągi zawierające 'python'

```sh
x cht -s python
```

Przykład: rekurencyjnie wyszukaj 'python' we wszystkich ściągach

```sh
x cht -s -r python
```

Przykład: wyszukaj 'PYTHON' bez rozróżniania wielkości liter

```sh
x cht -s -i PYTHON
```

Przykład: wyszukaj z '.py' jako granicą słowa

```sh
x cht -s -b .py
```

Przykład: pobierz ściągę Pythona dla początkujących

```sh
x cht --learn python
```

Przykład: pobierz kolekcję sztuczek one-liner w Pythonie

```sh
x cht 1line python
```

Przykład: pobierz kolekcję dziwnych przykładów w Pythonie

```sh
x cht weirdness python
```

Przykład: wypisz wszystkie dostępne ściągi

```sh
x cht -l
```

Przykład: pokaż wprowadzenie i przewodnik po cheat.sh

```sh
x cht -i
```

## Użycie

```sh
x cht [OPTIONS] [FLAGS] [SUB_COMMAND] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa polecenia, język programowania i ściągi (np. python/hello) |


## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--1line`, `:1line`, `1line` |  | Zbiór jednoliniowców dla języków programowania |
| `--weirdness` |  | Zbiór osobliwych przykładów w językach programowania |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `-h`, `--help` | Pokaż pomoc dotyczącą używania modułu cht |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x cht :intro](/pl/mod/cht/:intro.md) | wprowadzenie do cheat.sh, obejmujące najważniejsze pytania o użyciu |
| [x cht :list](/pl/mod/cht/:list.md) | wypisz wszystkie ściągi |
| [x cht --search](/pl/mod/cht/--search.md) | Szukaj po słowie kluczowym |
| [x cht :learn](/pl/mod/cht/:learn.md) | wyświetla ściągę „learn-x-in-minutes” danego języka, idealną na początek nauki |
| [x cht :h](/pl/mod/cht/:h.md) | Pobierz instrukcję użytkownika cheat.sh |
