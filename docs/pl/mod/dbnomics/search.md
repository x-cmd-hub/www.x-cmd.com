---
url: /pl/mod/dbnomics/search.md
---
# x dbnomics search

Przeszukiwanie zbiorów danych pełnym tekstem


::: tip
Wyniki wyszukiwania bywają niedokładne. Do znajdowania danych preferuj ścieżkę provider → dataset → series.
:::


## Przykłady

Przykład: wyszukaj GDP France

```sh
x dbnomics search "GDP France"
```

Przykład: wypisz wyniki wyszukiwania w JSON do użycia programistycznego

```sh
x dbnomics search --json "unemployment"
```

## Użycie

```sh
x dbnomics search [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Zapytanie wyszukiwania |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--limit` | Liczba elementów do zwrócenia (maks. 100) |
| `--offset` | Liczba elementów do pominięcia |
